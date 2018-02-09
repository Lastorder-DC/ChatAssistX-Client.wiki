먼저 저장소의 [https://github.com/Lastorder-DC/ChatAssistX-Client/blob/refactor/config.example.json](config.example.json) 파일을 엽니다.

이 파일은 JSON 파일로, JSAssist로 설정할 수 없는 여러 설정과 플러그인/프로바이더의 설정을 담고 있습니다.

**중요 : beta1 단계에서 외부이미지 사용은 권장하지 않습니다. 시청자가 설정파일 주소를 알아낼 수 있는 문제점이 있습니다.**

![Config.json setting guide](https://user-images.githubusercontent.com/18280396/35366952-465e0d12-01bf-11e8-9748-26b997edd27d.PNG)

위 이미지를 참고하여 설정을 마친 뒤, gist를 생성하셔야 합니다.
Github 계정이 있는경우 로그인하시거나, 익명으로 생성하실수 있습니다.(로그인하시는 것이 추후 관리에 편합니다.)
Github 가입법은 http://all-record.tistory.com/161 http://recoveryman.tistory.com/251 등 블로그를 참고하시면 편합니다.

1. Github Gist에 접속합니다.

![Gist creation](https://user-images.githubusercontent.com/18280396/35367048-b8fe86f8-01bf-11e8-9676-cbfd019cbb04.PNG)
2. 위 사진과 같이 설정파일 본문을 붙여넣습니다.

3. Create secret gist 버튼을 클릭합니다. !!! 중요 !!! Create public gist 클릭시 설정값이 타인에게 노출될 수 있으며 secret gist 역시 주소가 노출될 경우 타인이 설정값을 볼 수 있습니다.

4. (로그인으로 생성한 경우에만) 만들어진 페이지를 즐겨찾기 해주세요. 나중에 설정파일 수정시 필요합니다.

5. 수정은 Edit 버튼 클릭으로 가능합니다. !!! 중요 !!! 실수로 수정 페이지에서 make public를 누르지 않도록 주의해주세요.

![raw button](https://user-images.githubusercontent.com/18280396/35367182-5d7ef62c-01c0-11e8-947b-718f653ae050.png)
6. config.json 옆 raw를 클릭해 접속한 페이지의 주소가 ChatAssistX 연동에 필요한 주소입니다. 복사해주세요.(!!! 중요 !!! 설정 변경시마다 이 주소가 바뀝니다. 거꾸로 수정 후에도 주소를 바꾸지 않으면 예전 설정을 그대로 불러올 수 있습니다. 이를 이용해 환경별 설정을 분리할수 있습니다)