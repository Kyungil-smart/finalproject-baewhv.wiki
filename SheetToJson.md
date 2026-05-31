## 구글 시트를 tsv의 데이터로 받아와 프로젝트 내부에서 json형태로 변환 후 이를 파싱할 c#(RawData)클래스 및 Addressable 등록을 위한 시스템 입니다

- 시트의 url로 이루어진 `string`과 각 시트의 gid, 시트이름 의 형태로 이루어진 `Dictionary`를 가지고 있습니다 

### LoadAndConvert 의 역할 

1. url을 기준으로 시트의 고유id를 받아옵니다, 이후 string 형태로 addressable에 등록하기 위한 asset기준의 상대 경로와 os상의 절대경로를 만들어줍니다 
2. 이후 using문을 통해 시트다운을 시작해 다운종료 시점에 데이터 통신을 종료해줍니다 
3. 초기에 선언한 딕셔너리의 내부를 돌면서 `key`를 `gid`로 `value`를 `name`으로 다시 받아온 뒤 `"https://docs.google.com/spreadsheets/d/{sheetId}/export?format=tsv&gid={gid}"`를 통해 시트 다운로드를 시작합니다 
4. 이후 TsvToC로 c# 파일을 가공하고 TsvToJson으로 json 데이터 파일을 가공후 설정해둔 상대경로와 절대경로에 저장해 줍니다 