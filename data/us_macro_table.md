# 美國總體經濟數據：待確認項目

> 更新時間：2026-12-16 22:13 UTC  
> 其他已成功指標仍會在背景抓取、接受來源修訂並更新Cache，只是不顯示於本表。
> Conference Board原始回應會保存至 `data/us_macro_debug/`，供後續判斷GitHub Actions實際收到的HTML。

| 指標 | 最新資料月份 | 來源 | 抓取方式 | 官方序列／定義 | 2026/11/30 | 2026/10/31 | 2026/09/30 | 2026/08/31 | 2026/07/31 |
|---|---:|---|---|---|---:|---:|---:|---:|---:|
| 中小企hiring plan | 2026/11/30 | NFIB | REST API（NFIB SBET getTotals2） | Plans to Increase Employment | 8.755 | 5.797 | 6.341 | 5.074 | 4.397 |
| Job Plentiful | 2026/11/30 | The Conference Board | HTML（Conference Board官方發布頁） | Jobs plentiful | 30.8 | 26.7 | 23.6 | 27 | 24.6 |
| Job Hard to get | 2026/11/30 | The Conference Board | HTML（Conference Board官方發布頁） | Jobs hard to get | 18.4 | 21.4 | 21.9 | 19.5 | 21.5 |
| CB | 2026/11/30 | The Conference Board | HTML（Conference Board官方發布頁） | Consumer Confidence Index | 103.3 | 91.9 | 84.2 | 88.6 | 90.2 |
| 密大_Current | 2026/11/30 | University of Michigan | CSV（University of Michigan官方下載檔） | ICC | 49.4 | 46.7 | 50.9 | 51.9 | 54.8 |
| 密大_Expect | 2026/11/30 | University of Michigan | CSV（University of Michigan官方下載檔） | ICE | 52.9 | 48.8 | 46.3 | 51.5 | 55.4 |

## Census MARTS 零售銷售原始資料

> 以下為API回傳的全部季調月銷售額（data_type_code=SM、seasonally_adj=yes）。
> 控制組採用Census MARTS官方彙總代碼 `441X`（Auto and Other Motor Vehicle Dealers）。

| category_code | Census分類名稱 | 2026/11/30 | 2026/10/31 | 2026/09/30 | 2026/08/31 | 2026/07/31 |
|---|---|---:|---:|---:|---:|---:|
| 44000 | Retail Trade | 654679 | 655392 | 653746 | 648652 | 639263 |
| 441 | Motor Vehicle and Parts Dealers | 137693 | 137724 | 139217 | 139501 | 138578 |
| 441X | Auto and Other Motor Vehicle Dealers | 125530 | 125544 | 127069 | 127459 | 126750 |
| 442 | Furniture and Home Furnishings Stores | 10770 | 10721 | 10952 | 10555 | 10538 |
| 443 | Electronics and Appliance Stores | 7906 | 7820 | 7817 | 7796 | 7646 |
| 444 | Building Material and Garden Equipment and Supplies Dealers | 44345 | 44399 | 43999 | 44305 | 44233 |
| 445 | Food and Beverage Stores | 85857 | 85325 | 85313 | 84709 | 84556 |
| 4451 | Grocery Stores | 77897 | 77370 | 77387 | 76774 | 76589 |
| 446 | Health and Personal Care Stores | 40807 | 40399 | 39941 | 39353 | 38777 |
| 447 | Gasoline Stations | 64667 | 68261 | 67001 | 63781 | 61509 |
| 448 | Clothing and Clothing Accessories Stores | 26879 | 26402 | 26482 | 26505 | 26327 |
| 44W72 | Retail Trade and Food Services, ex Auto and Gas | 546378 | 542708 | 540335 | 537220 | 529828 |
| 44X72 | Retail Trade and Food Services, Total | 748738 | 748693 | 746553 | 740502 | 729915 |
| 44Y72 | Retail Trade and Food Services, ex Auto | 611045 | 610969 | 607336 | 601001 | 591337 |
| 44Z72 | Retail Trade and Food Services, ex Gas | 684071 | 680432 | 679552 | 676721 | 668406 |
| 451 | Sporting Goods, Hobby, Musical Instrument, and Book Stores | 8971 | 8800 | 8791 | 8734 | 8640 |
| 452 | General Merchandise Stores | 81852 | 81825 | 81765 | 81825 | 81233 |
| 4522 | Census API未附標籤，請依category_code判斷 | 3993 | 3977 | 3979 | 3933 | 3985 |
| 453 | Miscellaneous Store Retailers | 16009 | 15961 | 15757 | 16288 | 15759 |
| 454 | Nonstore Retailers | 128923 | 127755 | 126711 | 125300 | 121467 |
| 722 | Food Services and Drinking Places | 94059 | 93301 | 92807 | 91850 | 90652 |

## 更新警告

- Atlanta Fed: 404 Client Error: Not Found for url: https://www.atlantafed.org/error
- ADP: ADP Pay Insights ZIP could not be parsed; https://payinsights.adp.com/artifacts/us_wage/20261216/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261215/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261214/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261213/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261212/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261211/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261210/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261209/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261208/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261207/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261206/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261205/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261204/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261203/documents/ADP_PAY_history.zip: response is not a ZIP file (text/html) | https://payinsights.adp.com/artifacts/us_wage/20261202/documents/ADP_PAY_history.zip: ADP base-pay history returned no usable data for: changer, stayer
- NY Fed SCE: NY Fed workbook missing sheets: Five-year ahead Infl Exp
