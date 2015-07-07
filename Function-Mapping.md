Nuvi 프레임워크는 각 Map Provider이 제공하는 비슷한 유형의 기능들을 하나의 API로 호출할 수 있도록 통합해야 하므로 좌표 이동, 지도 확대/축소 등의 기능을 각 Map Provider가 제공하는 API와 매핑해야 한다.

Initialize 시에 지정된 Map Provider를 읽어 해당 Provider로 작성된 function을 호출하도록 매핑한다.

매핑 해야 할 기능들은 다음과 같다.

