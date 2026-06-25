# google ads R&D

- 가장 먼저 [google admob](https://admob.google.com/intl/ko/home/?_gl=1*1hrsz91*_up*MQ..*_ga*MTUyNjgzNjU2LjE3ODIzNzI5OTM.*_ga_6R1K8XRD9P*czE3ODIzNzI5OTIkbzEkZzEkdDE3ODIzNzM4OTkkajU5JGwwJGgw) 페이지에 가입 
- 이후 홈 탭에서 앱 추가를 통해 앱ID를 확보해야합니다 (테스트용 id 발급은 따로 없는 것으로 보임) 앱ID의 영우 앱 생성 이후 설정 탭에 들어가면 찾을 수 있다 
- 이후 광고 단위 형식을 선택 (선택을 통한 광고 시청을 하는 리워드 타입이 제일 잘 맞을 것으로 예상됨)을 통해 광고 단위 ID도 발급을 받게 되면 사전 준비는 끝난다
- 일단 나는 테스트를 위해 테스트 광고 id를 사용할 예정이다 (테스트 계정에서 광고단위ID 이용시 제제를 당할 수 있다고 함) [테스트 광고 ID](https://developers.google.com/admob/android/test-ads?hl=ko)

- 이후 유니티에서 사용하기 위한 sdk [구글 ads SDK](https://github.com/googleads/googleads-mobile-unity/releases/tag/v11.2.0)를 받아줍니다 
- 다운 받은 유니티 패키지 적용 이후 
<img width="587" height="777" alt="image" src="https://github.com/user-attachments/assets/d9fdc4b5-72ef-4e30-873d-e557fd4f3d73" />
세팅 페이지로 들어가서 
<img width="352" height="103" alt="image" src="https://github.com/user-attachments/assets/0b4dff78-0688-4f58-84fd-5771110bf304" />
앱 id 부분에 발급받은 id들을 입력 까지가 구글 ads 사용을 위한 준비 작업