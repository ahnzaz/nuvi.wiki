2015-07-06 특정 좌표 공간 대체 맵 프로바이더 기능
특정 좌표 공간과 Map Provider를 지정하여 지도 상의 그 부분만 다른 Map Provider를 보여주는 기능
좌표공간과 Map Provider를 매개변수로 가지며 해당 영역만 새로 DIV로 호출하여 기존 Map Container 상위에 Overlay 한다.

2015-07-09 Overlay data auto load 기능
CustomOverlay를 생성하기 위한 데이터를 가져오는 Ajax function을 위임 받으면 프레임워크가 자동으로 좌표 지역 변경시마다 해당 지역의 Overlay를 로드하여 보여주는 기능

PathRoute Class
Coordinate의 순서를 갖는 List를 묶어서 Path로 보여주는 기능 -> PathOverlay 생성 필요