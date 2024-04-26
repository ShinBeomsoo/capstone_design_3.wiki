# API List
| API 종류 | API 명 | 설명 |
|:---:|:---|:---|
|Restaurant|restaurants|인허가 음식점 목록|
||restaurants/{id}|특정 음식점 정보|
|Mobum|mobums|모범 음식점 목록|
||mobums/{id}|특정 모범 음식점 정보|
|Measure|measures|음식점 행정 처분 내역 목록|

# Detail
## Restaurant
인허가 음식점 데이터를 제공합니다
### `restaurants`
#### Request
- 요청 방식

|Method|Request URL|
|:---:|:---|
|GET|`/v1/restaurants`|

- 파라미터

|Parameter|Type|Required|Description|
|:---:|:---:|:---:|:---|
|name|str|`선택`||

#### Response

## Mobum
모범 음식점 데이터를 제공합니다
## Measure
음식점 행정 처분 데이터를 제공합니다