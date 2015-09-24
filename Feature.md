# Event stabilizer.
"center_changed" 나 "bounds_changed" 등의 이벤트는 과도하게 자주 발생하기에 EventListener 등록 function에서 알아서 일정시간의 이벤트 발생은 무시하도록 지원하는 기능