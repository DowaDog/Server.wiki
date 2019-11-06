## Jenkins로 CI/CD 구현하기

### CI/CD 란?

- CI (Continuous Integration) 

  개발자가 commit할 때마다 변경사항이 합쳐져 자동으로 빌드, 테스트되는 과정을 포함한다. 
  테스트를 통과하면 부하 테스트나 개발팀이 직접 테스트를 진행할 수 있는 staging environment에 자동으로 배포된다. 
  이를 통해 실제 배포과정에서 발생할 수 있는 오류들을 미리 확인하고 방지할 수 있다.

- CD (Continuous Delivery)

  CI의 확장판으로, staging environment에서의 모든 과정을 통과하면 간단한 조작(버튼, 명령어 등)을 통해 실제 서비스 환경에 자동으로 배포할 수 있는 기능을 추가한 것을 말한다.
  실제 서비스로 배포되기 전, 리뷰 승인과 같은 사람의 조작이 필요하기 때문에 Continuous Deployment보다 안전하다고 느낄 수도 있다. Continuous Delivery의 장점을 최대한으로 살리기 위해서는 작은 변경사항 단위로 pipeline(CI/CD 일련의 과정)을 진행시켜 해당 기능에 대한 오류검증을 쉽게 하도록 해야 한다.

- CD (Continuous Deployment)

  Continuous Delivery와는 다르게 pipeline을 모두 통과한 변경사항이 개발팀의 조작없이도 실제 서비스 환경에 자도으로 배포되는 것을 말한다.
  개발자들의 직접적인 테스트가 없기 때문에 pipeline 과정 중에 진행되는 테스트의 질이 상당히 중요하다.

현재까지 느낀 CI/CD를 하는 이유

1. 반복작업을 싫어하는 개발자들의 특성상 매 변경사항마다 빌드, 배포를 자동화하여 좀 더 편리한 개발환경을 구축한다.
2. 휴먼이 놓칠 수도 있는 에러를 방지한다.
   ![image](https://blogfiles.pstatic.net/MjAxODEyMDRfNzAg/MDAxNTQzOTMwMDU4MDI1.Nrg3F0XdrCYnS2vNBXUX5oyF5Dds7JPoYVT4BQIHWkgg.bVbUbzVLqfXFXgqTKs6pNcH8gpYtU2CrEMxgIExnDaQg.JPEG.dkgoggog21/ce9d6ee43b9fa3b8bc5828cf7d36e040cf8f1a66796e2a28b2552e67cf3d02ee55ca57531f25eb3dc9aba3d0e6f4b3ddff62e515120538e0a56ec7daaea1ee95d4ac5673b613.jpg?type=w1)

### 도입배경

본 프로젝트는 3주라는 상당히 짧은 시간 내에 개발이 완료되어야 하기 때문에 빌드 및 배포 과정에서의 시간절약이 필요하다. 그래서 가장 대중적으로 사용되고 있는 Jenkins를 이용해 모든 변경사항들을 자동으로 빌드하고 master branch인 경우에만 자동으로 배포되어질 수 있도록 구현하였다.

Jenkis와 다른 CI툴 비교

- vs gitlab ci

  1. gitlab ci는 gitlab과 긴밀히 연동되어 있으며 상당히 간편한 문법으로 작성하기 쉽다는 장점이 있다.
  2. gitlab ci는 plugin이 없이도 다양한 기능을 제공하나 jenkins는 plugin을 통해야만 사용할 수 있는 기능들이 존재하기 때문에 plugin hell에 빠질 수 있다.
  3. jenkins 다양한 오류상황에 대한 정보가 많으며 조건문을 사용해 프로그래밍하듯 Jenkinsfile을 구현할 수 있다.


- vs teamcity

  1. 두 CI툴 모두 gitlab과의 연동이 가능하나 teamcity는 사용사례가 너무 적다.
  2. jenkins는 무료다. jenkins 승

- 개인적인 비교

  1. Jenkins가 더 하기 쉽다고들 하짐나 gitlab ci는 yml문법에 적응하기만 하면 Jenkins보다 구현에 더 용이하다고 느껴진다.
  2. gitlab ci와 jenkins는 사용사례가 많아 문제가 발생할 때 금방 보고 따라할 수 있지만 teamcity는 정말 하나도 없었다.
  3. jenkins의 장점으로 꼽히는 다양한 플러그인이 오히려 필요한 기능을 써야할 때마다 설치해야 해서 귀찮게 느껴졌다.

### 결과

Jenkins는 여러 스테이지가 하나의 CI/CD를 구성하는 pipeline으로 구현하였다.
각 스테이지는 npm 빌드, gradle 빌드, 테스트 서버 배포, 프론트/백엔드 서버 배포로 구성되어있으며 테스트 서버는 develop branch에서, 프론트와 백엔드 서버는 master branch에서 배포되게 구현하였다.
마지막으로 모든 pipeline의 결과는 slack을 통해 전달된다.

## ![image](  https://obosa.s3.ap-northeast-2.amazonaws.com/obosa/readme/jenkins-blueOcean.png  )



![image]( https://obosa.s3.ap-northeast-2.amazonaws.com/obosa/readme/jenkins.png )

- **어려웠던 점**

  CI/CD는 프로그래밍처럼 직접 돌리는 것이 아니기 때문에 작성한 Jenkinsfile이 적절하게 작동하는지 테스트하기가 어려웠다.

- **아쉬웠던 점**

  1. gitlab ci와 마찬가지로 application을 직접적으로 배포해주는 기능이 따로 존재하지 않아 프론트/백엔드 서버를 백그라운드로 실행시켰다.
     이 방법외에 생각이 나질않아 하였지만 여전히 꼼수같다고 느껴진다.
     이전 gitlab ci에서는 별도의 서버를 사용해 배포하려는 서버를 실행시켜주었는데 그것과 이것의 차이가 무엇인지 모르겠다.

  2. gitlab webhook을 통해 날아오는 데이터들(branch정보, 사용자 닉네임과 아이디 등)을 사용할 수 있다는 것을 너무 늦게 알았다. branch에 따른 별도의 stage 구현을 위해 pipeline이 아닌 multi branch pipeline을 시도했던 적이 있었는데 gitlab과 연동을 제대로 시키지 못해 시간 낭비를 너무 많이 했었다.
     해당 기능은 gitlab 서버를 띄워서 사용해야 했던 것 같다.

- **향후 발전 방향**

  1. 현재의 CI/CD는 master branch에 push가 되면 묻지도 따지지도 않고 바로 배포한다. develop branch에서 test 서버를 별도로 띄운뒤 확인을 하지만 만약의 상황을 대비해 바로 배포하지 않고 테스트를 다시 한번 더 한 뒤에 배포를 시킬 수 있다면 좋을 것 같다.

  2. Blue/Green Deployment 전략을 통해 기존 서버가 내려가고 새로운 서버가 올라올 때 공백시간을 최소화해야 한다.

     - Blue/Green Deployment 

       동시에 두 개의 서버(Blue/Green)이 실행되면서 하나의 서버(Blue)만 프론트의 요청을 받는다. 만약 새로 배포된 내용이 있다면 프론트의 요청을 받고 있는 Blue가 아닌 Green이 업데이트되고 프론트에서의 요청을 Blue에서 Green으로 보내주면서 서버가 갱신될 때의 공백시간을 줄이는 전략이다.

  3. 배포를 위해 백그라운드에서 서버를 실행시키는 방법이 아닌 좀 더 우아한 방법을 찾아 적용한다.