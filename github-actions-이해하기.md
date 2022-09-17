REF : https://docs.github.com/en/actions   
도움 받은 고마운 팀원 링크 : https://github.com/QBChaining/QBChaining-BE/issues/95#issue-1368637703   

***

### CI / CD 구현 이유
* 코드의 잦은 수정과 배포 후 뒤늦은 에러 발견은 협업에서의 아주 부정적인 요소로 느낌   
위와 같은 이유를 개선하기 위하여 CI / CD 구현을 진행하였습니다.

### 선택지
* Jenkins

* GitHub Actions

### Why gihhub actions?
* **저희 프로젝트는 규모가 크지않아 GitHub Actions가 적합하다고 판단하였습니다.**    
     
Jenkins와 GitHub Actions는 CI / CD 를 궁금해본 사람이라면 쉽게 알 수 있는 키워드 입니다.   
Jenkins 같은 경우를 보았을때 장점은 CI / CD 역할을 그대로 가지고 있으며 규모가 작은 프로젝트의 경우, 설정하는데 리소스 낭비가 발생할 수 있다는 부분이 눈에 띄게 되어 규모가 크지 않은  저희 프로젝트에는 부적합하다 생각하였습니다.


Jenkins는 . Jenkins는 빌드, 테스트, 배포와 관련된 소프트웨어 개발 부분을 자동화하고, 지속적인 통합과 지속적인 배포를 제공하는 데 도움을 줍니다. 

Github Actions 의 가장 큰 이점은 Github 과의 연계성이라고 생각합니다.   

GitHub Actions는 GitHub이 완전 관리하는 서비스이기 때문에 워크플로우를 실행하기 위해 인프라를 어떻게 확장할지, 어떻게 운영할지 몰라도 잘 이용할 수 있는게 장점이라 생각합니다.   
( Jenkins는 러닝커브가 긴 편이라고 생각이 들며 그렇다면 6주 프로젝트에서는 치명적일수 있다고 판단 - 팩트 정보는 아님으로 주관들이 모인 결론임을 기억해주세요! )   
저희의 프로젝트가 Github 저장소를 활용하고 있기 때문에 별다른 세팅 없이도 쉽게 이용할 수 있습니다.
또 한 별다른 툴을 설치하지 않아도 Github Repository 에서 바로 사용할 수 있다는 장점도 같이 있습니다.


***


### GitHub 작업의 구성 요소
Github Action을 이해하기 위해서 알아야 하는 개념은 Workflow, Event, Job, Step, Action, Runner 등이 있음
* Workflow   
여러 Job으로 구성되고, Event에 의해 트리거될 수 있는 자동화된 프로세스
최상위 개념
Workflow 파일은 YAML으로 작성되고, Github Repository의 .github/workflows 폴더 아래에 저장됨   
* Event   
Workflow를 Trigger(실행)하는 특정 활동이나 규칙
예를 들어 다음과 같은 상황을 사용할 수 있음
특정 브랜치로 Push하거나
특정 브랜치로 Pull Request하거나
특정 시간대에 반복(Cron)
Webhook을 사용해 외부 이벤트를 통해 실행
자세한 내용은 [Events that trigger workflows](https://help.github.com/en/actions/reference/events-that-trigger-workflows#external-events-repository_dispatch) 참고   
* Job  
Job은 여러 Step으로 구성되고, 가상 환경의 인스턴스에서 실행됨
다른 Job에 의존 관계를 가질 수 있고, 독립적으로 병렬 실행도 가능함   
* Step   
Task들의 집합으로, 커맨드를 날리거나 action을 실행할 수 있음   
* Action   
Workflow의 가장 작은 블럭(smallest portable building block)
Job을 만들기 위해 Step들을 연결할 수 있음
재사용이 가능한 컴포넌트
개인적으로 만든 Action을 사용할 수도 있고, Marketplace에 있는 공용 Action을 사용할 수도 있음
[Github Marketplace](https://github.com/marketplace?type=actions)와 [Github Actions Repository](https://github.com/actions/)에서 확인 가능   
* Runner   
Gitbub Action Runner 어플리케이션이 설치된 머신으로, Workflow가 실행될 인스턴스
Github에서 호스팅해주는 Github-hosted runner와 직접 호스팅하는 Self-hosted runner로 나뉨
Github-hosted runner는 Azure의 Standard_DS2_v2로 vCPU 2, 메모리 7GB, 임시 스토리지 14GB
[Self-hosted runners](https://help.github.com/en/actions/automating-your-workflow-with-github-actions/adding-self-hosted-runners) 참고