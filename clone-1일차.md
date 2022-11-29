Welcome to the dapharm_clone wiki!

어제 적고서는 그냥 꺼버림...

done
1. html 레이아웃을 어떻게 나누면 좋을지 한번 잡아봄
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FMureG%2FbtrSkEkHfHO%2FaCETkWVLnkr1JcKUWoe1g1%2Fimg.png)
대충 이런식...

2. (util) ul-li로 각각 리스트 만들어줌
3. (util) 만든 li들 위치 조정하면서 백그라운드에 색 넣음 
-> 처음에는 그냥 backgroud에 컬러를 넣어서 작업하려다가, 하단에 민트색 선이 있어 홈페이지와 똑같이 이미지로 처리함
4. (util) li에 커서를 올리면 "새창으로 이동"이 뜨면서 해당 게시판이 새 창으로 뜨도록 설정 + 이동할 링크까지 걸어줌
-> <a> 엘리먼트에 title, target 속성을 주어 설정

5. (header) 로고 및 li로 메뉴 생성, 위치 잡아주고 hover로 메뉴 폰트에 색 들어가도록 설정
-> hover를 <a>에 걸어주었음!

todo
1. (header) 메뉴 네비게이션 추가하기(자바스크립트로)
-> css에서 hover로 해보려고 했는데 그러면 앵커에 걸어야 하지 않나?.. 이미 div로 잡아놔서 JS로 해야 할 것 같음
2. (header) 메뉴 채워주기
-> 메뉴에 메뉴가 또 있어서 마저 넣어주어야 함(근데 자바스크립트 구현 하고 할 거임)

log
- 막상 혼자 해보려니까 서치도 어렵고 모든 게 다 어렵다.
html이랑 css는 나름 홈페이지 보면서 위치랑 다 잘 잡았는데... JS 구현 열심히 해야겠다.
div 엘리먼트에 class="on" 붙였다가 떼는 거 다시 연습하기