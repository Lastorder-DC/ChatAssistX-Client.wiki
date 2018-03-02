config.json 파일은 ChatAssistX를 각 방송의 사정에 맞게 설정하는데 쓰이는 파일입니다. 이 파일은 JSON 파일로, JSAssist로 설정할 수 없는 여러 설정과 플러그인/프로바이더의 설정을 담고 있습니다.

먼저, gist를 생성하셔야 합니다.
Github 계정이 있는경우 로그인하시거나, 익명으로 생성하실수 있습니다.(로그인하시는 것이 추후 관리에 편합니다.)
Github 가입법은 http://all-record.tistory.com/161 http://recoveryman.tistory.com/251 등 블로그를 참고하시면 편합니다.

1. [Github Gist](https://gist.github.com/)에 접속합니다.

2. 저장소의 [config.json](https://github.com/Lastorder-DC/ChatAssistX-Client/blob/master/config.example.json) 파일의 내용을 복사하여 붙여넣습니다. 

3. 다음을 참고하여 내용을 알맞게 수정합니다. 

![preset-streamer](https://laafaan.github.io/BrCfgs/img/aaa/1.PNG)

     preset: 기본적으로 사용할 JSAssist 프리셋명입니다. 방송 중 !!preset (프리셋명) 명령어로 변경 가능합니다.
     theme: 기본적으로 사용할 ChatAssistX 테마명입니다. 방송 중 !!theme (테마명) 명령어로 변경 가능합니다.
     allowExternalSource: 외부 이미지 허용 여부입니다. true이면 허용, false면 거부입니다.
     allowEmoticon: 디시콘 허용 여부입니다.
     ignoreMQEmoticon: 마퀴태그(움직이는글자) 내부 디시콘 허용여부입니다. 허용시 마퀴태그 안 디시콘은 움직이지 않습니다.
     ignoreNickname: 채팅에 표시되지 않을 닉네임을 입력합니다. ex) 나이트봇/싹둑을 표시하지 않으려면 "nightbot,싹둑"
     enableTwitchEmoticon: 트위치 이모티콘 허용여부입니다. 거부시 sssSSS, BloodTrail과 같은 텍스트로 표시됩니다.
     TwitchEmoticonsize: 트위치 이모티콘 사이즈를 결정합니다. 1.0/2.0/3.0이 가능하며 숫자가 클 수록 큽니다.
     streamer: 플랫폼별 스트리머 닉네임을 설정합니다. 스트리머 전용 명령어를 사용하는 데 필요합니다.

![chat](https://laafaan.github.io/BrCfgs/img/aaa/2.PNG)

     chat: JSAssist 미연결시 JSAssist 프리셋을 대신하여 사용하는 설정입니다.
     platformIcon: 플랫폼(트위치/카카오/유튜브)별 아이콘을 표시합니다.
     platform: 표시될 플랫폼을 설정합니다.
     animation: 채팅의 애니메이션을 설정합니다.
     chatfade: 채팅이 사라지는데 걸리는 시간을 설정합니다.
     font: 채팅창의 폰트를 설정합니다.
     fontUsernameSize: 닉네임의 크기를 설정합니다.
     fontUsernameColor: 닉네임의 색을 rgb로 설정합니다.
     fontChatSize: 채팅 내용의 크기를 설정합니다.
     fontChatColor: 채팅 내용의 색을 rgb로 설정합니다.
     backgrondColor: 채팅창의 배경색을 rgb로 설정합니다.
     chatBackgroundAlpha: 채팅창의 투명도를 설정합니다. 0에 가까울수록 투명하며 1에서 완전 불투명해집니다.

![themes](https://laafaan.github.io/BrCfgs/img/aaa/3.PNG)

     themes: 테마에 대한 설정을 다룹니다. 여러 테마를 등록하여 !!theme (테마명) 명령어로 바꿀 수 있습니다.
     jsassist: 테마 이름이 들어가는 부분입니다.
         css: 테마 css 파일의 주소를 지정합니다. \["css 주소 1","css 주소 2",...,""\] 형태로 입력합니다.
         js: 테마 js 파일의 주소를 지정하는 부분입니다. (아직 미구현 상태입니다.)
         image.streamer: 스트리머용 뱃지 이미지 파일의 주소를 입력합니다.
         image.moderator: 모더레이터용 뱃지 이미지 파일의 주소를 입력합니다. (아직 미구현 상태입니다.)

![plugins-style](https://laafaan.github.io/BrCfgs/img/aaa/4.PNG)

     plugins: 플러그인들의 사용 여부와 플러그인별 설정입니다.
         command: command 플러그인이 없어져서 사용하지 않습니다. 이 세 줄은 삭제하셔도 됩니다.
         dccon: 디시콘 플러그인입니다.
             use: 사용시 true, 미사용시 false를 입력합니다.
             config.address: 디시콘 json 파일 주소를 입력합니다. 디시콘 json 작성 방법은 작성 예정입니다.
             config.twitch/twitch_sub: 트위치 이모티콘 json 주소를 입력합니다.
         style: 스타일 플러그인입니다. 굵은글씨/이탤릭체/취소선/강제개행을 명령어를 이용해 사용 가능하게 합니다.

![replace/block](https://laafaan.github.io/BrCfgs/img/aaa/5.PNG)

     replace: replace 플러그인입니다. 채팅 내용 중 특정 단어를 바꿔줍니다.
     block: block 플러그인입니다. 채팅 내용 중 특정 단어가 들어갔거나, 특정 닉네임의 채팅을 표시하지 않습니다.

![provider](https://laafaan.github.io/BrCfgs/img/aaa/6.PNG)

     provider: 프로바이더를 설정합니다.
     JSAssist: JSAssist 또는 TAPIC으로 연결합니다.
         use: 사용여부를 설정합니다.
         config.oauth: 트위치에서 발급받은 인증키를 설정합니다. (TAPIC 이용시)
         config.do_not_use_tapic/config.do_not_use_jsassist: 둘 중 하나만 true여야 합니다. false인 쪽으로 연결합니다.
         do_not_use_jsassist 항목이 원래 파일에 존재하지 않으므로 위 사진처럼 입력하셔야 합니다.
         channelname: 채널 이름을 입력합니다. 닉네임이 아닌 id를 입력해야 합니다. (트위치/TAPIC 사용시)
     mixer: mixer를 사용합니다.
         use: 사용여부를 설정합니다.
         channelid: 채널 아이디를 입력합니다.


4. Create secret gist 버튼을 클릭합니다. !!! 중요 !!! Create public gist 클릭시 설정값이 타인에게 노출될 수 있으며 secret gist 역시 주소가 노출될 경우 타인이 설정값을 볼 수 있습니다.

5. (로그인으로 생성한 경우에만) 만들어진 페이지를 즐겨찾기 해주세요. 나중에 설정파일 수정시 필요합니다.

6. 수정은 Edit 버튼 클릭으로 가능합니다. !!! 중요 !!! 실수로 수정 페이지에서 make public를 누르지 않도록 주의해주세요.

![raw button](https://user-images.githubusercontent.com/18280396/35367182-5d7ef62c-01c0-11e8-947b-718f653ae050.png)
7. config.json 옆 raw를 클릭해 접속한 페이지의 주소가 ChatAssistX 연동에 필요한 주소입니다. 복사해주세요.(!!! 중요 !!! 설정 변경시마다 이 주소가 바뀝니다. 거꾸로 수정 후에도 주소를 바꾸지 않으면 예전 설정을 그대로 불러올 수 있습니다. 이를 이용해 환경별 설정을 분리할수 있습니다)


