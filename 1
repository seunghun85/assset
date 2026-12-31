import os
import json
import time
import requests
import xml.etree.ElementTree as ET
from datetime import datetime
from dateutil.relativedelta import relativedelta

API_KEY = os.environ.get("DATA_GO_KR_KEY", "")
URL = "https://apis.data.go.kr/1613000/RTMSDataSvcAptTradeDev/getRTMSDataSvcAptTradeDev"

# 전국 주요 시/도 및 시/군/구 법정동 코드 (앞 5자리)
REGIONS = {
    "서울특별시": {
        "11110": "종로구", "11140": "중구", "11170": "용산구", "11200": "성동구", "11215": "광진구",
        "11230": "동대문구", "11260": "중랑구", "11290": "성북구", "11305": "강북구", "11320": "도봉구",
        "11350": "노원구", "11380": "은평구", "11410": "서대문구", "11440": "마포구", "11470": "양천구",
        "11500": "강서구", "11530": "구로구", "11545": "금천구", "11560": "영등포구", "11590": "동작구",
        "11620": "관악구", "11650": "서초구", "11680": "강남구", "11710": "송파구", "11740": "강동구"
    },
    "경기도": {
        "41111": "수원시 장안구", "41113": "수원시 권선구", "41115": "수원시 팔달구", "41117": "수원시 영통구",
        "41131": "성남시 수정구", "41133": "성남시 중원구", "41135": "성남시 분당구", "41150": "의정부시",
        "41171": "안양시 만안구", "41173": "안양시 동안구", "41190": "부천시", "41210": "광명시",
        "41220": "평택시", "41281": "고양시 덕양구", "41285": "고양시 일산동구", "41287": "고양시 일산서구",
        "41290": "과천시", "41310": "구리시", "41360": "남양주시", "41390": "시흥시",
        "41450": "하남시", "41461": "용인시 처인구", "41463": "용인시 기흥구", "41465": "용인시 수지구",
        "41480": "파주시", "41570": "김포시", "41590": "화성시", "41630": "양주시"
    },
    "인천광역시": {
        "28110": "중구", "28140": "동구", "28177": "미추홀구", "28185": "연수구",
        "28200": "남동구", "28237": "부평구", "28245": "계양구", "28260": "서구"
    },
    "부산광역시": {
        "26260": "동래구", "26290": "남구", "26350": "해운대구", "26440": "강서구",
        "26470": "연제구", "26500": "수영구", "26710": "기장군"
    },
    "대구광역시": {
        "27110": "중구", "27140": "동구", "27170": "서구", "27200": "남구",
        "27230": "북구", "27260": "수성구", "27290": "달서구", "27710": "달성군"
    },
    "대전광역시": {
        "30110": "동구", "30140": "중구", "30170": "서구", "30200": "유성구", "30230": "대덕구"
    },
    "광주광역시": {
        "29110": "동구", "29140": "서구", "29155": "남구", "29170": "북구", "29200": "광산구"
    },
    "울산광역시": {
        "31110": "중구", "31140": "남구", "31170": "동구", "31200": "북구", "31710": "울주군"
    },
    "세종특별자치시": {
        "36110": "세종시"
    }
}

def get_last_3_months():
    now = datetime.now()
    return [(now - relativedelta(months=i)).strftime("%Y%m") for i in range(3)]

def fetch_region(lawd_cd, months):
    records = []
    for ym in months:
        params = {
            "serviceKey": API_KEY,
            "LAWD_CD": lawd_cd,
            "DEAL_YMD": ym,
            "pageNo": "1",
            "numOfRows": "1000"
        }
        try:
            res = requests.get(URL, params=params, timeout=15)
            root = ET.fromstring(res.content)
            for item in root.findall(".//item"):
                # 해제(취소) 거래 제외
                if (item.findtext("cdealType") or "").strip() == "O":
                    continue
                # 층수 4층 이상만 필터링
                try:
                    floor = int((item.findtext("floor") or "0").strip())
                except ValueError:
                    continue
                if floor < 4:
                    continue

                price_str = (item.findtext("dealAmount") or "0").replace(",", "").strip()
                price = int(price_str) if price_str.isdigit() else 0
                area = float((item.findtext("excluUseAr") or "0").strip())
                y = (item.findtext("dealYear") or "").strip()
                m = (item.findtext("dealMonth") or "").strip().zfill(2)
                d = (item.findtext("dealDay") or "").strip().zfill(2)

                records.append({
                    "date": f"{y}-{m}-{d}",
                    "dong": (item.findtext("umdNm") or "").strip(),
                    "apt": (item.findtext("aptNm") or "").strip(),
                    "area": round(area, 2),
                    "floor": floor,
                    "price": price  # 만원 단위
                })
        except Exception as e:
            print(f"Error {lawd_cd} {ym}: {e}")
        time.sleep(0.1)

    records.sort(key=lambda x: x["date"], reverse=True)
    return records

def main():
    os.makedirs("data", exist_ok=True)
    months = get_last_3_months()

    for sido, guguns in REGIONS.items():
        for code, name in guguns.items():
            data = fetch_region(code, months)
            with open(f"data/{code}.json", "w", encoding="utf-8") as f:
                json.dump(data, f, ensure_ascii=False)
            print(f"{sido} {name}({code}): {len(data)}건 저장")

    meta = {
        "updated_at": datetime.now().strftime("%Y-%m-%d %H:%M"),
        "regions": REGIONS
    }
    with open("data/regions.json", "w", encoding="utf-8") as f:
        json.dump(meta, f, ensure_ascii=False, indent=2)

if __name__ == "__main__":
    main()
