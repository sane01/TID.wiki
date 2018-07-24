
### Array.forEach
##### 배열 전체를 돌며 해당 배열의 요소에 직접 어떤 작업을 수행하고 싶을때 적합
##### 배열 전체를 돌때, 요소마다 콜백 함수를 실행하며 이 콜백함수의 인자는 다른 모든 메서드와 동일한 순서의 인자를 갖는다. 첫번째 인자는 현재 배열 요소의 값이고, 두번째 인자는 현재 배열요소의 위치(index)이며 물론 0부터 시작한다. 세번재 인자는 현재 돌고 있는 배열 자체를 가르킨다.  메서드 수행 후 undefined 를 리턴한다.

    const testArray=["a", "b", "c", "d", "e"];
    testArray.forEach(function(item, index, array) {
	    array[index] = item + "EDIT";
	});
	// 메서드 수행 후 원본 배열
	["aEDIT", "bEDIT", "cEDIT", "dEDIT", "eEDIT"]

### Array.map
##### 배열 전체를 돌며 배열값을 사용해서 "또 다른 배열"을 만들고 싶을 때 매우 적합
##### 원본 배열은 건들지 않고 그 값들만을 사용해서 혹은 약간 변형해서 새로운 배열을 만들어야할 필요가 있을때 유용하다.

    // 원본 배열
    const testArray=["a", "b", "c", "d", "e"];
    // 배열의 모든 요소에 NEW라는 문자열을 더하기
    // 메서드 수행 후 리턴값은 새로운 배열
    const newArray = testArray.map(function(item, index, array){
	    return item + "NEW";
    });
    // 메서드 수행 후 원본 배열
    console.log(testArray);
    ["a", "b", "c", "d", "e"]
    //메서드 수행 후 생성된 배열
    ["aNEW", "bNEW", "cNEW", "dNEW", "eNEW"]

### Array.some
##### 배열 요소 중에서 하나라도 특정 조건을 만족하는지 알고 싶을 때 매우 적합
##### 메서드 수행 중 콜백에서 한번이라도 true 값을 리턴하면 바로 메서드 수행을 중단하고 true를 리턴하며, 전체 요소를 다 돌때까지 콜백에서 true를 리턴하지 않으면 false를 리턴한다.

    // 원본배열
    const testArray=["a", "b", "c", "d", "e"];
    // 배열 중에서 b가 있으면 true를 리턴, 
    // 메서드 수행 중 true가 리턴되면 메서드 수행을 중단하고 true를 리턴
    testArray.some(function(item, index, array) {
	    console.log(index + "번째 요소: " + item);
	    return !!~item.search("bbb");
	});
    
### Array.every
##### 배열의 모든 요소가 특정 조건을 만족하는지 알고 싶을 때 적합

### Array.filter
##### 배열에서 특정 케이스만 필터링해서 추출해서 새로운 배열로 만들고 싶을때 적합
##### 메서드 수행 중 콜백에서 true를 리턴하는 경우 해당 배열 요소를 추출해서 새로운 배열에 추가하고, 메서드가 종료될 때 이렇게 추출된 배열 요소만으로 이루어진 새로운 배열을 리턴한다.

### Array.reduce
##### 배열 요소들을 하나씩 돌며, 이전 콜백의 리턴값을 previous item으로 넘겨 받아 어떤 작업을 수행하고 싶을 때 적합
##### Promise를 활용한 비동기 작업의 순차적 실행 등에 이용하는 등 유용.
##### 요소마다 콜백 함수를 실행. 첫 번째 인자는 이전 콜백 함수에서 리턴한 값이고, 두번째 인자는 현재 배열 요소의 값이고, 세번째 인자는 현재 배열요소의 위치(index)이며 물론 0부터 시작한다. 네번째 인자는 현재 돌고 있는 배열 자체를 가르킨다.  콜백 함수 뒤에 인자를 하나 더 줄 수 있는데, 이 인자는 첫 콜백함수에 previousItem으로 주입될 값이다.

    const testArray=[1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    // 각 콜백마다 리턴값을 previousItem으로 넘겨받아 어떤 작업을 수행
    // 메서드가 종료되면 마지막 콜백의 리턴값을 리턴
    const result = testArray.reduce(function(previousItem, currentItem, index, array){
	  return previousItem + currentItem;
	  }, 0);
	  console.log(testArray);
	  [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
	  // 메서드 수행 후 리턴값은 0부터 10까지의 합
	  console.log(result); 
	  55