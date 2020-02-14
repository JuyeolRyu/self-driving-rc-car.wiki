Houghlines Transform
## **1. Hough Transform**
직선을 표현하는 방법을 x,y평면(image space) => 기울기,절편평면(parameter space) 으로 옮기는 것이다.
따라서 image space에서 하나의 직선은 parameter space에서 하나의 점으로 표현이 가능하다.
![](https://mblogthumb-phinf.pstatic.net/MjAxNjEyMjVfMjc5/MDAxNDgyNjQyNTg0NjE1.82_ILqpD5-OWybndPpl6wwLrRy8UXDI_KAs0VxILRnIg.GWuNg1jM5bG94RFN2L7JZwc3GvNt_1_HpRU1CoSroJsg.PNG.windowsub0406/image.png?type=w800)

위의 과정과 같이 parameter space로 옮기면 기울기가 y축과 평행한 직선은 표현할수 있는 방법이 없다는 문제가 있어서 ρ-θ(원점과의거리, 각도)로 표현하는 hough space가 등장해서 해결되었다
![](https://mblogthumb-phinf.pstatic.net/MjAxNjEyMjVfNDcg/MDAxNDgyNjQ4ODgyNzU0.c1aEJ1VN3zthTmvlY6qEAjDE4MCtsFnQ18VjuzAM734g.hVVCO6Q2RCD1MpPXnfEkEvM0oe0uR2ZKsAJi7LJ07usg.PNG.windowsub0406/image.png?type=w800)

## **2. 파이썬 cv2.HoughLinesP**
* ## 파이썬에서 HoughLine Transform을 하기 위해서는 아래의 과정이 필요하다.
    1. 영상을 회색으로 만들기
    2. blur 효과
    3. canny edge로 edge 검출
    4. ROI 관심영역 설정
    5. Hough transform
    6. 결과
* ## 함수 형태와 인자
    * **cv2.HoughLinesP(img, rho, theta, threshold, np.array([]), minLineLength, maxLineGap)**
    * rho : 원점에서 직선까지의 거리를 얼마씩 증가시키면서 조사할것인지
    * theta 
    * threshold : 직선이라고 판단하기 위한 최소 교차점(hough space에서)
    * min_line_len : 하나의 선이라 판단하는 최소 길이
    * max_line_gap : 선위의 점들 사이의 최대 길이(이거 넘어가면 다른 선이라 판단)