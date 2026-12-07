#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
船舶订单速递 — 每日自动抓取脚本 (GitHub Actions 用)
流程: 抓国际船舶网订单动态列表 -> 逐篇抓正文 -> 规则抽取结构化字段
      -> 按 source_url+news_title 去重 -> 合并进 data.js -> 更新 META
纯标准库实现，无需 pip 依赖。GBK 自动转码。
"""
import os, re, json, html, sys, time
from datetime import datetime, timezone, timedelta
import urllib.request, urllib.error

BASE = os.path.dirname(os.path.abspath(__file__))
DATA_JS = os.path.join(BASE, 'data.js')
LIST_URL = 'https://www.eworldship.com/app/news/listview?id=781'
HOST = 'https://www.eworldship.com'
UA = {'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120 Safari/537.36'}

FIELDS = ['ship_type','ship_type_sub','capacity_value','capacity_unit','capacity_bucket',
'quantity','quantity_option','unit_price','price_currency','price_text','total_price',
'shipyard','owner','deal_date','delivery_date','news_title','news_summary','source_name',
'source_url','image_key','tags','publish_date']


def http_get(url, retries=3):
    for i in range(retries):
        try:
            req = urllib.request.Request(url, headers=UA)
            with urllib.request.urlopen(req, timeout=25) as resp:
                raw = resp.read()
            # 站点为 GBK 编码
            for enc in ('gbk', 'gb18030', 'utf-8'):
                try:
                    return raw.decode(enc)
                except UnicodeDecodeError:
                    continue
            return raw.decode('utf-8', errors='ignore')
        except Exception as e:
            if i == retries - 1:
                print('FETCH_FAIL', url, str(e), file=sys.stderr)
                return ''
            time.sleep(2)
    return ''


def clean_text(s):
    s = re.sub(r'<script.*?</script>', ' ', s, flags=re.S | re.I)
    s = re.sub(r'<style.*?</style>', ' ', s, flags=re.S | re.I)
    s = re.sub(r'<[^>]+>', ' ', s)
    s = html.unescape(s)
    return re.sub(r'\s+', ' ', s).strip()


def fetch_list():
    """返回 [{url,title}]，只取近日期的 NewOrder 文章"""
    doc = http_get(LIST_URL)
    items = []
    for href, title in re.findall(r'href=["\']([^"\']*NewOrder_[^"\']+)["\'][^>]*>([^<]*)', doc):
        url = href if href.startswith('http') else HOST + href
        title = clean_text(title)
        if title and url not in [x['url'] for x in items]:
            items.append({'url': url, 'title': title})
    return items


def fetch_article(url):
    """返回 {title, date, source, paragraphs, summary}"""
    doc = http_get(url)
    if not doc:
        return None
    tm = re.search(r'<title>(.*?)</title>', doc, re.S)
    title = clean_text(tm.group(1)) if tm else ''
    title = re.sub(r'[-—]\s*(新签订单|国际船舶网).*$', '', title).strip()

    dm = re.search(r'(20\d{2}[-/]\d{1,2}[-/]\d{1,2})\s+\d{1,2}:\d{2}', doc)
    date = ''
    if dm:
        date = dm.group(1).replace('/', '-')
        y, m, d = date.split('-')
        date = '%s-%02d-%02d' % (y, int(m), int(d))

    sm = re.search(r'_share_desc\s*=\s*[\'"]([^\'"]+)[\'"]', doc)
    if not sm:
        sm = re.search(r'<meta[^>]*name=["\']description["\'][^>]*content=["\']([^"\']+)', doc, re.I)
    summary = clean_text(sm.group(1)) if sm else ''

    i = doc.find('id="nArticle"')
    if i < 0:
        i = doc.find("id='nArticle'")
    paras = []
    if i >= 0:
        seg = doc[i:i + 15000]
        seg = re.sub(r'<script.*?</script>', ' ', seg, flags=re.S | re.I)
        for block in re.findall(r'<p[^>]*>(.*?)</p>', seg, re.S | re.I):
            t = clean_text(block)
            if len(t) > 15:
                paras.append(t)
        if not paras:
            for line in re.split(r'<br\s*/?>', seg):
                t = clean_text(line)
                if len(t) > 15:
                    paras.append(t)
    return {'title': title, 'date': date, 'summary': summary, 'paragraphs': paras}


# ---------- 规则抽取 ----------
SHIP_TYPES = [
    ('LNG运输船', ['lng运输船', 'lng船', 'lng carrier', '液化天然气船']),
    ('LPG运输船', ['lpg', 'vlgc', 'vlac', '液化石油气', '乙烯运输']),
    ('汽车运输船', ['汽车运输船', '汽车滚装', 'pctc', 'vehicle carrier']),
    ('化学品船', ['化学品船', 'chemical tanker']),
    ('集装箱船', ['集装箱船', '集装箱', 'container ship', 'boxship']),
    ('油船', ['油船', '油轮', 'vlcc', 'suezmax', 'aframax', 'mr型', '成品油船', '原油船', 'vlac']),
    ('散货船', ['散货船', 'bulker', 'newcastlemax', '好望角型', '海岬型', '巴拿马型', '谷物船', '散货船']),
    ('海工船', ['海工船', 'osv', '平台供应船', '氨燃料加注船', '加注船']),
    ('游轮/客船', ['游轮', '邮轮', '客船', '豪华游轮']),
    ('多用途船', ['多用途船', 'mpv', '多用途']),
]
IMAGE_KEYS = {
    'LNG运输船': 'lng', 'LPG运输船': 'lpg', '集装箱船': 'container',
    '汽车运输船': 'pctc', '化学品船': 'chemical', '油船': 'vlcc',
    '散货船': 'bulk', '海工船': 'bulk', '多用途船': 'bulk', '游轮/客船': 'pctc',
}


def detect_ship_type(text):
    """只用标题+摘要判断船型，且优先取最靠前出现的关键词，避免正文背景信息污染"""
    t = text.lower()
    hits = []
    for name, kws in SHIP_TYPES:
        for kw in kws:
            pos = t.find(kw)
            if pos >= 0:
                hits.append((pos, name))
                break
    if not hits:
        return '其他'
    hits.sort()
    return hits[0][1]


def extract_number_unit(text):
    """返回 (value, unit, bucket) 取最显著的运力数字"""
    t = text.replace(',', '')
    cands = []
    for m in re.finditer(r'(\d+(?:\.\d+)?)\s*(TEU|CEU)', t, re.I):
        cands.append((float(m.group(1)), 'TEU'))
    for m in re.finditer(r'(\d+(?:\.\d+)?)\s*(?:载重吨|DWT)', t, re.I):
        cands.append((float(m.group(1)), 'DWT'))
    for m in re.finditer(r'(\d+(?:\.\d+)?)\s*万\s*(?:载重吨|DWT)', t, re.I):
        cands.append((float(m.group(1)) * 10000, 'DWT'))
    for m in re.finditer(r'(\d+(?:\.\d+)?)\s*(?:立方米|CBM)', t, re.I):
        cands.append((float(m.group(1)), 'm³'))
    for m in re.finditer(r'(\d+(?:\.\d+)?)\s*万\s*立方米', t, re.I):
        cands.append((float(m.group(1)) * 10000, 'm³'))
    if not cands:
        return ('', '', '未披露')
    # 取最大的运力数字作为主口径
    val, unit = max(cands, key=lambda x: x[0])
    return (str(int(val)), unit, size_bucket(val, unit))


def size_bucket(v, unit):
    if unit == 'DWT':
        if v < 40000: return '小型'
        if v < 80000: return '中型'
        if v < 200000: return '大型'
        return '超大型'
    if unit == 'TEU':
        if v < 3000: return '小型'
        if v < 8000: return '中型'
        if v < 15000: return '大型'
        return '超大型'
    if unit == 'CEU':
        if v < 4000: return '小型'
        if v < 7000: return '中型'
        if v < 9000: return '大型'
        return '超大型'
    if unit == 'm³':
        if v < 50000: return '小型'
        if v < 100000: return '中型'
        if v < 200000: return '大型'
        return '超大型'
    return '未披露'


def extract_quantity(text):
    m = re.search(r'(\d+)\s*艘', text)
    if m:
        return m.group(1)
    for cn, num in [('一','1'),('二','2'),('两','2'),('三','3'),('四','4'),('五','5'),
                    ('六','6'),('七','7'),('八','8'),('九','9'),('十','10')]:
        if re.search(cn + r'\s*艘', text):
            return num
    return ''


def extract_price(text):
    """返回 (unit_price万美元, currency, price_text)。单船价合理区间: 100万~20000万美元"""
    def ok(v):
        return 100 <= v <= 50000
    t = text.replace(',', '').replace(' ', '')
    m = re.search(r'(\d+(?:\.\d+)?)\s*亿\s*美元', t)
    if m and ok(float(m.group(1)) * 10000):
        v = float(m.group(1)) * 10000
        return (str(int(v)), 'USD', m.group(0))
    m = re.search(r'(\d+(?:\.\d+)?)\s*万\s*美元', t)
    if m and ok(float(m.group(1))):
        return (str(int(float(m.group(1)))), 'USD', m.group(0))
    m = re.search(r'(\d+(?:\.\d+)?)\s*亿\s*(?:元|人民币)', t)
    if m and ok(float(m.group(1)) * 10000):
        v = float(m.group(1)) * 10000
        return (str(int(v)), 'CNY', m.group(0))
    m = re.search(r'(\d+(?:\.\d+)?)\s*万\s*(?:元|人民币)', t)
    if m and ok(float(m.group(1))):
        return (str(int(float(m.group(1)))), 'CNY', m.group(0))
    return ('', '', '')


def parse_article(art, url):
    title = art['title']
    summary = art['summary']
    paras = art['paragraphs']
    # 核心信息 = 标题 + 摘要（摘要缺失时用正文首段），避免正文背景数据污染
    lead = title + ' ' + (summary if summary else (paras[0] if paras else ''))
    full = ' '.join(paras)
    info = lead + ' ' + full

    stype = detect_ship_type(lead)          # 船型只看标题+摘要，避免正文背景污染
    qty = extract_quantity(lead) or extract_quantity(info)
    cap, unit, bucket = extract_number_unit(lead + ' ' + full[:600])
    # 价格：标题+摘要优先；否则从正文取"本合同"句，剔除明确的背景对比句
    price, cur, ptext = extract_price(lead)
    if not price:
        deal_parts = []
        for p in paras[:4]:
            # 按句切分，丢掉"作为参考/克拉克森数据显示/目前|高于去年同期"这类背景句
            for sent in re.split(r'[。；]', p):
                if re.search(r'作为参考|克拉克森|数据显示|高于去年同期|低于去年同期', sent):
                    continue
                deal_parts.append(sent)
        price, cur, ptext = extract_price(' '.join(deal_parts))

    # 交付期：要求完整 xxxx年x月 或 xxxx年 或 xxxx年第x季度
    delivery = ''
    dm = re.search(r'(20\d{2}\s*年第?\s*[一二三四1234]\s*季度|20\d{2}\s*年\s*\d{1,2}\s*月|20\d{2}\s*年)', info)
    if dm:
        delivery = dm.group(1).strip()

    # 船厂/船东：从摘要提取，去掉前面的动词/介词
    def strip_lead(s):
        return re.sub(r'^(再次选择选择|再次选择|放弃|选择|与|由|在|向|和|为|给|向|向|获|拿下|承建|建造|及|并|，|,|\s)+', '', s).strip()

    shipyard, owner = '', ''
    ym = re.search(r'([\u4e00-\u9fa5]{2,10}(?:重工|船业|造船|船厂|海工|船坞|船舶))', lead)
    if ym:
        shipyard = strip_lead(ym.group(1))
    om = re.search(r'([\u4e00-\u9fa5A-Za-z]{2,14}(?:航运|船东|海运|Shipping|Marine|Corporation|Corp))', lead)
    if om:
        owner = strip_lead(om.group(1))

    sub = ''
    if cap and unit:
        sub = '%s%s%s' % (cap, unit, stype)

    rec = {k: '' for k in FIELDS}
    rec.update({
        'ship_type': stype,
        'ship_type_sub': sub,
        'capacity_value': cap,
        'capacity_unit': unit,
        'capacity_bucket': bucket,
        'quantity': qty,
        'quantity_option': '',
        'unit_price': price,
        'price_currency': cur,
        'price_text': ptext,
        'total_price': '',
        'shipyard': shipyard,
        'owner': owner,
        'deal_date': '',
        'delivery_date': delivery,
        'news_title': title,
        'news_summary': summary or (paras[0][:200] if paras else ''),
        'source_name': '国际船舶网',
        'source_url': url,
        'image_key': IMAGE_KEYS.get(stype, 'bulk'),
        'tags': ','.join([x for x in [stype, shipyard, owner] if x]),
        'publish_date': art['date'],
    })
    return rec


# ---------- data.js 读写 ----------
def load_data():
    s = open(DATA_JS, encoding='utf-8').read()
    mm = re.search(r'window\.META\s*=\s*(\{.*?\})\s*;', s, re.S)
    mo = re.search(r'window\.ORDERS\s*=\s*(\[.*\])\s*;?\s*$', s, re.S)
    meta = json.loads(mm.group(1)) if mm else {}
    orders = json.loads(mo.group(1)) if mo else []
    return meta, orders


def key_of(r):
    return (str(r.get('source_url', '')).strip(), str(r.get('news_title', '')).strip())


def save_data(meta, orders):
    orders = sorted(orders, key=lambda r: (r.get('publish_date') or '', int(r.get('id') or 0)), reverse=True)
    for i, r in enumerate(orders, 1):
        r['id'] = i
    now = datetime.now(timezone(timedelta(hours=8))).strftime('%Y-%m-%d %H:%M')
    meta['updateTime'] = now
    meta['total'] = len(orders)
    out = 'window.META=' + json.dumps(meta, ensure_ascii=False, separators=(',', ':')) + ';\n'
    out += 'window.ORDERS=' + json.dumps(orders, ensure_ascii=False, separators=(',', ':')) + ';'
    open(DATA_JS, 'w', encoding='utf-8').write(out)
    return now


def main():
    meta, orders = load_data()
    existing = set(key_of(r) for r in orders)
    items = fetch_list()
    print('列表抓到 %d 篇候选文章' % len(items), file=sys.stderr)
    added = []
    for it in items[:40]:  # 限制抓取数量，避免过多请求
        if it['url'] in [r.get('source_url') for r in orders]:
            continue
        art = fetch_article(it['url'])
        if not art or not art['date']:
            continue
        rec = parse_article(art, it['url'])
        if not rec['news_title']:
            continue
        k = key_of(rec)
        if k in existing or not k[1]:
            continue
        existing.add(k)
        added.append(rec)
        time.sleep(0.5)
    if added:
        orders.extend(added)
        now = save_data(meta, orders)
        print(json.dumps({'added': len(added), 'total': len(orders), 'updateTime': now,
                          'titles': [r['news_title'] for r in added]}, ensure_ascii=False))
    else:
        print(json.dumps({'added': 0, 'total': len(orders), 'note': 'no new orders'}, ensure_ascii=False))


if __name__ == '__main__':
    main()
# yf11
chuanbodingdan
