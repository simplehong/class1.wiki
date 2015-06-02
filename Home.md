## 참고 기술

[TOC]

### Architecture

##### wander world(NodeJS)

> [slideshar of wanderworld](http://www.slideshare.net/rockdoli/nodejs-productioninwanderworldforgdgupload)

![Wander world](http://image.slidesharecdn.com/nodejs-production-in-wanderworld-for-gdg-upload-140828032600-phpapp01/95/nodejs-production-8-638.jpg?cb=1409214463)

![deploy](http://image.slidesharecdn.com/nodejs-production-in-wanderworld-for-gdg-upload-140828032600-phpapp01/95/nodejs-production-19-638.jpg?cb=1409214463)

![source structure](http://image.slidesharecdn.com/nodejs-production-in-wanderworld-for-gdg-upload-140828032600-phpapp01/95/nodejs-production-21-638.jpg?cb=1409214463)

### WIKI

##### Gollum(markdown)

> github에서 만든 gollum.   
> [https://github.com/gollum/gollum](https://github.com/gollum/gollum)

+ git 기반의 위키
    + gollum 위키상에서 수정했을 경우 자동 commit
    + but. 파일 직접수정하면 직접 commit
+ 설치
    + gem install gollum (ruby & sinatra)
    + ruby -r rubygems -e "p Gem.path" (install path)
    + bunble install
        + ASCIIDoc -- `brew install asciidoc` on mac or `apt-get install -y asciidoc` on Ubuntu
        + Creole -- `gem install creol`e
        + Markdown -- `gem install redcarpet`
        + GitHub Flavored Markdown -- `gem install github-markdown`
        + Org -- `gem install org-ruby`
        + Pod -- `Pod::Simple::HTML` comes with Perl >= 5.10. Lower versions should install Pod::Simple from CPAN.
        + RDoc
        + ReStructuredText -- `easy_install docutils`
        + Textile -- `gem install RedCloth`
        + MediaWiki -- `gem install wikicloth`
    


### script

##### SSE(Server-Sent Events)

- 장점
	- 전통적인 HTTP를 통해 통신하므로 다른 프로토콜이 필요가 없습니다.
	- 재접속 처리 같은 대부분의 저수준 처리가 자동으로 됩니다.
	- 표준 기술답게 IE를 제외한 브라우저 대부분을 지원합니다.
	- HTML과 JavaScript만으로 구현할 수 있으므로 현재 지원되지 않는 브라우저(IE 포함)도 polyfill을 이용해 크로스 브라우징이 가능합니다. (여기서 polyfill이란 브라우저가 지원하지 않는 API를 플러그인이나 JavaScript 등으로 흉내 내 구현한 것을 뜻합니다.)

- WebSocket과 Server-Sent Events   

	완전한 양방향 통신을 지원하는 WebSocket이 SSE보다 더 매력적으로 보일 수 있습니다. WebSocket 또한 표준 기술인데다 양방향 통신이고 브라우저 지원 범위도 더 넓습니다.   
	그렇지만 WebSocket이 SSE보다 항상 더 좋은 것은 아닙니다. 채팅이나 게임 같이 사용자가 서버의 데이터에 즉각 반응해야 하는 경우라면 WebSocket을 사용하는 것이 더 효율적이겠지만 많은 경우 클라이언트 측에서의 반응은 필요가 없습니다. 주식차트, 뉴스피드, 푸시 노티피케이션 등이  대표적인 예입니다.   
	브라우저 지원 부분에서도 SSE가 더 유리한 측면이 있습니다.    WebSocket은 브라우저가 지원하지 않을 때에는 서버 측에서 이에 대응하는 fallback 프로토콜을 별도로 구현해야만 합니다. 반면, SSE는 클라이언트 기술이기 때문에 서버 측 구현을 더 복잡하게 하지 않고도 브라우저가 JavaScript만 지원한다면 polyfill을 이용하여 구현이 가능합니다.   
	따라서 상황에 따라 복잡한 WebSocket을 이용하는 것보다는 간단한 SSE를 통해 구현하는 것이 여러 가지로 유리할 수 있습니다.

##### JQUERY

+ 셀렉터

| 셀렉터의 종류 | 셀렉터 표현 방법 |
|--------|--------|
| All Selector | $("*") |
| ID Selector | $("#id") |
| Element Selector | $("elementName") |
| Class Selector | $(".className") |
| Multiple Selector | $("select1, selector2,selectorN") |

+ Class Selector
	getElementByClassName() 메서드와 동일한 역할을 수행(IE8이상)   
    $("div.myClassName") --> div 의 class 명이 myClassName인 것만 선택

+ Attribute Selector

| 형식(셀렉터) | 설명 |
|----|----|
| $(Selector[attr]) | attr 속성(attribute)값을 가지는 Selector요소와 일치 |
| $(Selector[attr="value"]) | attr 속성의 값이 value와 동일한 값인 Selector요소와 일치 |
| $(Selector[attr!="value"]) | attr 속성의 값이 value와 같지 않은 값인 Selector요소와 일치 |
| $(Selector[attr^="value"]) | attr 속성의 값이 value값으로 시작하는 Selector요소와 일치 |
| $(Selector[attr$="value"]) | attr 속성의 값이 value값으로 끝나는 Selector요소와 일치 |
| $(Selector[attr*="value"]) | attr 속성의 값이 value값을 포함하는 Selector요소와 일치 |
| $(Selector[attr~="value"]) | attr 속성의 값이 공백과 함께 value값을 포함하는 Selector요소와 일치 |

ex)
`$("div > a[href='http://www.sqler.com']").css("background", "#CCC");`

+ jQuery 계층 접근 셀렉터의 종류

| 형식(셀렉터) | 셀렉터 표현식 |
|----|----|
| Child Selector | $("parent > child") |
| Descendant Selector | $("ancestor descendant") |
| Next Adjacent Selector | $("prev + next") |
| Next Siblings Selector | $("prev ~ siblings") |

##### Canvas를 이용한 사용자 추적 (by html5)

- Canvas fingerprinting(canvas 지문 채취)는 브라우저 쿠키 없이 웹사이트에 접속한 사용자를 uniquely 하게 식별하여 추적하는 브라우저 fingerprint 기술 중 하나. (식별 정확도가 100%가 아니기 때문에, 광고 타겟팅에만 주로 사용.)
- 사용중인 곳: 미국 백악관 사이트 를 포함하여 상위 1만개의 사이트중 5.5% 이상이 사용하고 있다.
	- Rap Genius, CBS, YouPorn 등
	- [사용중인 사이트를 정리한 사이트](https://securehomes.esat.kuleuven.be/~gacar/sticky/index.html)
	- 사용하는 곳 중 95%가 AddThis가 만든 Canvas Fingerprinting 스크립트를 사용.


	<!DOCTYPE html>
	<html>
	<body>

	<canvas id="myCanvas">
		Your browser does not support the HTML5 canvas tag.
	</canvas>

	<script>
		var c = document.getElementById("myCanvas");
		var ctx = c.getContext("2d");
        
		var txt = "BrowserLeaks,com <canvas> 1.0";
		ctx.textBaseline = "top";
		ctx.font = "14px 'Arial'";
		ctx.textBaseline = "alphabetic";
		ctx.fillStyle = "#f60";
		ctx.fillRect(125,1,62,20);
		ctx.fillStyle = "#069";
		ctx.fillText(txt, 2, 15);
		ctx.fillStyle = "rgba(102, 204, 0, 0.7)";
		ctx.fillText(txt, 4, 17);
        
		c.toDataURL.replace("data:image/png;base64,","");
	</script>
	</body>
	</html>

### environment

##### docker

+ 하나의 리눅스에서 여러 컨테이너를 정렬하여 사용하므로 쓸모없는 VM정크를 99.9%까지 최소화 할 수 있다. 
+ Xen이나 KVM보다 4~6배 많은 인스턴스를 생성할 수 있다.
+ openVZ, LXC 와 유사한 오픈소스
+ 단점
	+ os 가상화로 동일한os만 사용 가능
		+ openVZ의 경우 리눅스계열을 다 사용할 수 있었음.
		+ vagrant의 경우 vm ware나 virtual box를 이용한 가능화 cli로 다 사용 가능(리눅스 계열)
+ 추가 알아볼 사항
	+ 페펫, chef, vagrant, openVZ

##### varnish

+ Varnish는 BSD 라이선스를 따르는 오픈 소스 웹 캐시 소프트웨어

### monitoring

##### Kubernetes (container cluster management)

> Kubernetes is an open source implementation of container cluster management.

![kubernetes image](http://image.zdnet.co.kr/2014/08/29/IZbnJnHAYGOc9t2HHMQS.jpg)



##### PSI_Probe (Tomcat 모니터링 툴)

0. Lambda probe의 개발이 중단되고 구글에서 PSI probe로 진행되고 있음. [PSI Probe](http://code.google.com/p/psi-probe/ )

0. 사용방법

	0. probe.war 파일 다운로드
	0. Tomcat Manger GUI에 접속, war file to deploy에 probe.war파일 선택하고 deploy 클릭하여 자동 application 설치
	0. tomcat_home/webapps에 probe 디렉토리 생성 확인
	0. http://domain_name/probe에 접속하여 tomcat-users.xml에 설정한 id/passwd로 접속하여 사용

### Tool tip

##### chrome tool
[링크](http://www.itworld.co.kr/slideshow/91136?slide=2#stage_slide)

0. 윈도우 리사이저(Window Resizer)
    - 윈도우 리사이저를 사용하면 브라우저 창 크기를 즉석에서 조절할 수 있다. 필자는 이 도구를 정말 유용하게 활용하고 있다.
0. 컬러픽 아이드롭퍼(ColorPick Eyedropper) 
    - 컬러픽 아이드롭퍼는 픽셀 각각의 색을 추출할 수 있는 ‘스포이트’ 도구가 포함된 간편한 색상 선택 툴이다. 또한 웹 페이지의 특정 구역을 확대해서 보여주는 기능도 있다. 
0. 페이지 룰러(Page Ruler) 
    - 페이지 룰러는 이름에서 알 수 있듯이 웹 페이지의 이것저것을 측정하기 위한 도구다. 페이지 상단에 조작 컨트롤과 판독 표시줄이 추가되며 선택 영역과 가이드라인(옵션)을 제공한다. 
0. CSS뷰어(CSSViewer) 
    - CSS뷰어는 CSS 속성 뷰어다. 창을 통해 마우스가 위치한 영역의 ID와 글꼴, 텍스트, 색, 배경, 상자, 위치 및 효과 특성에 대한 정보를 보여준다. 
0. 폼 퍼저(Form Fuzzer) 
    - 폼 퍼저는 퍼징(fuzzing) 도구다. 즉, 테스트를 위해 양식에 잘못된 데이터, 예상과 다른 데이터 또는 무작위 데이터를 삽입하는 기능을 한다.
0. 사이트 스파이더(Site Spider) 
    - 사이트에서 깨진 링크를 찾아야 하는 경우, 그리고 특정 디렉터리나 도메인, 또는 기타 정규식으로 기술 가능한 요소로의 크롤링을 제한하려는 경우 사이트 크롤러가 필요하다.
0. 스크래퍼(Scraper) 
    - 스크래퍼는 웹 페이지 스크래핑용 도구이며 사용 방법은 단순하다. 스크랩할 웹 페이지 부분을 커서로 선택하고 마우스 오른쪽 버튼을 클릭한 다음 ‘비슷한 요소 스크랩(Scrape similar)’을 선택한다. 
0. JSON뷰(JSONView) 
    - JSON뷰는 JSON 콘텐츠 구문을 분석해서 읽기 편한 형식으로 출력하고 유효성을 검증한다. 또한 배열과 객체 섹션을 접어서 숨기는 기능을 활용하면 보다 쉽게 탐색할 수 있다. 
0. 유저-에이전트 스위처(User-Agent Switcher) 
    - 웹 애플리케이션을 테스트할 때는 다양한 브라우저가 각기 어떻게 처리되는지 확인해야 하는 경우가 많다. 유저-에이전트 스위처는 이러한 테스트에서 다양한 브라우저, 기기 또는 검색 엔진 스파이더로 위장하는 데 필요한 도구다.
0. 에딧디스쿠키(EditThisCookie)
    - 웹 개발자라면 항상 쿠키를 다루게 되는데, 에딧디스쿠키를 사용하면 쿠키 작업이 훨씬 더 쉬워진다. 쿠키 삭제, 편집, 작성, 검색, 내보내기와 가져오기를 지원한다.

### Open source

##### Seldon

+ 추천 알고리즘 기술 '셀던' 오픈소스로 공개 [링크](http://www.bloter.net/archives/216209)

### Troubleshooting

##### Eclipse 톰캣 비정상 종료로 인한 포트충돌 해결방안

+ 증상

![Eclipse 충돌](http://cfile23.uf.tistory.com/image/112744484F0C44551CC0CE)

+ 해결방안
    0. 해당 프로세스의 PID 확인

	`netstat -p tcp -ano`

    0. 8080, 8009 port 사용중인 pid kill

	> windows : `taskkill /f /pid [pid]`