<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Docker 개념 및 명령어 정리</h1>
<p>이 문서는 <strong>Docker의 기본 개념과 명령어</strong>를 정리한 GitHub Wiki용 문서입니다.
아래 내용을 참고하여 Docker의 주요 개념과 사용법을 쉽게 익힐 수 있습니다.</p>
<hr>
<h2>1. Docker 개념</h2>
<p>Docker는 <strong>컨테이너(Container) 기반 가상화 기술</strong>로, 애플리케이션을 빠르고 일관되게 배포할 수 있도록 도와줍니다.</p>
<h3>1.1 Docker의 주요 개념</h3>

개념 | 설명
-- | --
이미지(Image) | 컨테이너를 실행하기 위한 템플릿
컨테이너(Container) | 이미지를 실행한 독립적인 환경
볼륨(Volume) | 컨테이너가 종료되어도 데이터가 유지되는 저장소
네트워크(Network) | 컨테이너 간 통신을 위한 가상 네트워크
Docker Compose | 여러 컨테이너를 한 번에 실행할 수 있는 설정 파일


<h3>2.3 네트워크 관련 명령어</h3>
<pre><code class="language-cmd">wsl docker network ls  # 네트워크 목록 확인
wsl docker network create my_network  # 새로운 네트워크 생성
wsl docker network inspect my_network  # 네트워크 상세 정보 확인
wsl docker network connect my_network my_container  # 컨테이너를 네트워크에 연결
wsl docker network disconnect my_network my_container  # 컨테이너를 네트워크에서 분리
</code></pre>
<h3>2.4 컨테이너 간 통신 예제</h3>
<pre><code class="language-cmd">wsl docker network create my_network  # 네트워크 생성
wsl docker run -d --name container1 --network my_network ubuntu  # 컨테이너1 생성
wsl docker run -d --name container2 --network my_network ubuntu  # 컨테이너2 생성
</code></pre>
<ul>
<li>같은 <code inline="">my_network</code> 네트워크에 연결된 컨테이너끼리는 <code inline="">ping</code>을 통해 서로 통신할 수 있음.</li>
</ul>
<hr>
<h2>3. Docker 볼륨 개념</h2>
<p>Docker 컨테이너는 기본적으로 <strong>데이터가 컨테이너와 함께 삭제</strong>됩니다.<br>
**볼륨(Volume)**을 사용하면 컨테이너가 삭제되어도 데이터를 유지할 수 있습니다.</p>
<h3>3.1 Docker 볼륨이란?</h3>
<ul>
<li>컨테이너의 데이터를 <strong>영구적으로 저장</strong>할 수 있는 공간</li>
<li>컨테이너가 삭제되어도 볼륨의 데이터는 유지됨</li>
<li>여러 컨테이너 간 <strong>데이터 공유</strong> 가능</li>
</ul>
<h3>3.2 Docker 볼륨 관련 명령어</h3>
<pre><code class="language-cmd">wsl docker volume create my_volume  # 새로운 볼륨 생성
wsl docker volume ls  # 생성된 볼륨 목록 확인
wsl docker volume inspect my_volume  # 특정 볼륨의 상세 정보 확인
wsl docker volume rm my_volume  # 특정 볼륨 삭제
wsl docker volume prune  # 사용하지 않는 모든 볼륨 삭제
</code></pre>
<h3>3.3 컨테이너에서 볼륨 마운트하기</h3>
<pre><code class="language-cmd">wsl docker run -d --name my_container -v my_volume:/data ubuntu  # 기본적인 볼륨 마운트
wsl docker run -d --name my_container -v C:\host\data:/container/data ubuntu  # 호스트 디렉터리를 컨테이너에 마운트
</code></pre>
<h3>3.4 여러 컨테이너에서 같은 볼륨 사용</h3>
<pre><code class="language-cmd">wsl docker run -d --name container1 -v shared_volume:/data ubuntu
wsl docker run -d --name container2 -v shared_volume:/data ubuntu
</code></pre>
<ul>
<li><code inline="">container1</code>과 <code inline="">container2</code>가 같은 <code inline="">shared_volume</code>을 사용</li>
<li>컨테이너 간 데이터 공유 가능</li>
</ul>
<hr>
<h2>4. Docker Compose에서 볼륨 사용</h2>
<h3>4.1 Docker Compose 볼륨 설정 예제</h3>
<pre><code class="language-yaml">version: '3'
services:
  db:
    image: mysql
    volumes:
      - my_db_data:/var/lib/mysql
volumes:
  my_db_data:
</code></pre>
<ul>
<li><code inline="">my_db_data</code>라는 볼륨을 <code inline="">MySQL</code> 컨테이너에 연결</li>
<li>컨테이너를 삭제해도 <code inline="">my_db_data</code> 볼륨은 남아있음</li>
</ul>
<h3>4.2 실행 방법</h3>
<pre><code class="language-cmd">wsl docker-compose up -d  # Compose 실행
wsl docker-compose down  # Compose 종료
</code></pre>
<hr>
<h2>5. Docker 개념 요약</h2>
<ol>
<li><strong>컨테이너 기반 가상화 기술로 가볍고 빠름</strong></li>
<li><strong>이미지 → 컨테이너 실행 (불변 템플릿 vs 실행 환경 차이점 이해 필수)</strong></li>
<li><strong>컨테이너 데이터는 기본적으로 휘발성, 데이터를 유지하려면 볼륨 사용</strong></li>
<li><strong>여러 컨테이너 간 통신을 위해 Docker 네트워크 필요</strong></li>
<li><strong>Docker Compose를 활용하면 여러 컨테이너를 쉽게 관리 가능</strong></li>
</ol>
<hr>
<p>이제 <strong>이 문서를 GitHub Wiki에 그대로 올리면</strong><br>
<strong>Docker 개념, 네트워크, 볼륨, 명령어 정리까지 완벽한 문서가 될 거야!</strong> 🚀<br>
혹시 추가할 내용 있으면 말해줘! 😊</p></body></html><!--EndFragment-->
</body>
</html>