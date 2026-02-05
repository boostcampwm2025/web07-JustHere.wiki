## 📌 프로젝트 소개

<p align="center">
<img alt="딱여기로고" src="https://github.com/user-attachments/assets/b9c14e92-0c88-40e2-b43d-ef9681ea323d" />
</p>

딱! 여기는 여러 사람이 함께 모여야 하는 상황에서 "어디서 만날까?" 라는 복잡한 고민을

실시간 협업 보드 위에서 함께 정리해 나갈 수 있도록 도와주는 서비스입니다.


<br />

## 📌 서비스 설명

### 🗺️ 지역 설정하고 초대하기 (온보딩)

![온보딩](https://github.com/user-attachments/assets/4d98b211-f969-436d-90c3-543631a52882)

- 사람들을 초대하기 전에 어디서 만날지에 대한 지역을 먼저 설정합니다.
- 강남역, 홍대입구역 등 대략적인 위치를 설정하여 해당 위치 주변의 장소를 탐색할 수 있게 도와줍니다.
- 링크 공유를 통해 사람들을 초대할 수 있으며 공유받은 링크로 들어올 시 메인 페이지로 들어가게 됩니다.

<br/>

### 🎨 다같이 장소 고르기 (화이트보드)

![메인진짜](https://github.com/user-attachments/assets/cfaf9568-084e-4c5c-86f6-404a00808bf7)


- Socket.io + CRDT(Y.js) 기반 실시간 통신 화이트보드 환경을 제공합니다.
- 음식점, 카페 등 장소들을 카테고리 별로 여러개 등록할 수 있고 각 카테고리 별로 하나의 장소가 확정됩니다.
- 다른 사용자의 커서 위치를 볼 수 있고 **커서 챗**을 통해 간단한 의사소통을 할 수 있습니다.
  - 커서챗은 `/` 를 입력하면 활성화할 수 있습니다.
- 관심있는 지역을 검색하고 화이트보드에 **장소 카드**를 붙일 수 있습니다.
- **드로잉, 포스트잇, 텍스트 박스** 같은 화이트 보드 요소를 추가할 수 있습니다.
- 되돌리기, 다시 실행, 줌 인/아웃 등 단축키도 사용할 수 있습니다.

<br/>

### 🗳️ 하나의 장소로 확정하기 (투표)

![투표](https://github.com/user-attachments/assets/0e78d7e4-5382-418e-8476-26a27ffa603a)

- 방장이 투표를 시작하면 모두에게 토스트 메세지로 알림이 가게되고 사용자들은 투표에 참여할 수 있습니다.
- 가장 많은 투표를 받은 장소로 확정이 됩니다.
- 만약 투표가 동률일 시 결선 투표를 하게 되고 이 때는 중복 투표가 불가능해집니다.
- 결선 투표에서도 동률이 나왔을 경우 방장이 선택한 장소로 확정이 됩니다.

<br/>

### 🔗 모임 장소 공유 (결과)


![최종 결과](https://github.com/user-attachments/assets/bd90067d-a1da-4070-95b3-956a98a4237e)

- 다같이 결정한 장소 결과 목록을 확인하고 공유할 수 있습니다.
- 공유 받은 링크로 접속 시 해당 결과 페이지로 이동하게 됩니다.


<br />

## 📌 팀 소개

<h3 align="center">
안녕하세요. <code>붙캠마을 방범대</code>입니다👋</br/>
</h3>


<div align="center">

|                                                                                    J051                                                                                    |                                                                                   J262                                                                                   |                                                                     J005                                                                     |                                                                                     J097                                                                                     |                                                                                     J222                                                                                      |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| [<img src="https://i.namu.wiki/i/qWyoh8nA_DcTuY4gqcmkFC2k5Sbn8D6yVCVRQHMhJD-eRYtugUDNg6jP-v0VqbnFdCjL4jYrepNXw9ey8ouFAA.webp" width="100px">](https://github.com/ppochaco) | [<img src="https://i.namu.wiki/i/5Veq9acZq3uqIUMsQbKyf4wjHiuk500_e7LUTtdWvG_2m7Wax-Anb5bFATOMsQReegqabE05_P6Swl9h9vUl3g.webp" width="100px">](https://github.com/ho0010) | [<img src="https://upload.wikimedia.org/wikipedia/ko/4/4a/%EC%8B%A0%EC%A7%B1%EA%B5%AC.png" width="100px">](https://github.com/kang-min-seok) | [<img src="https://i.namu.wiki/i/zfd-NOPP39XJ49BUBLXu8d3SAPsYnpvqYviuQHzSe8FqI6DhYAaHp5Nx30dWi_Q5XGUcbczMfuSp1lOMAN3NvA.webp" width="100px">](https://github.com/U-Geon.png) | [<img src="https://i.namu.wiki/i/hWLEwQhnjvdoRZQhrgHMKAZjiSVPO5D86_nBD6OCVLHamm0dM7Ssv2KTfYgjJj-V_X3hMsgV-LeIgI7lmbqzhA.webp" width="100px">](https://github.com/withonewith) |
|                                                                                   [김아진](https://github.com/ppochaco)                                                                                   |                                                                                  [지호준](https://github.com/ho0010)                                                                                  |                                                                    [강민석](https://github.com/kang-min-seok)                                                                    |                                                                                     [류건](https://github.com/U-Geon)                                                                                     |                                                                                    [이혜린](https://github.com/withonewith)                                                                                     |

</div>

<br/>

> 팀 문화가 궁금하다면 [그라운드 룰](https://github.com/boostcampwm2025/web07-JustHere/wiki/%EA%B7%B8%EB%9D%BC%EC%9A%B4%EB%93%9C-%EB%A3%B0)을 참고해 주세요.