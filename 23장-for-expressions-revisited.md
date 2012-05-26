* flatMap
	- map의 수행 결과가 List인 경우 List 해체 작업을 수행해줌
	- 다중 for 문

			for ( x <- List(1,2,3,4,5); y<- List('a','b','c','d','e')) { 
				(x,y) 
			}

	- map, flatMap, filter 버젼으로 변경하는 예제

			scala> List(1,2,3,4,5)
			res1: List[Int] = List(1, 2, 3, 4, 5)

			scala> List('a','b','c','d','e')
			res2: List[Char] = List(a, b, c, d, e)

			scala> res1.flatMap( x => res2.map( y=> (x,y)) )
			res3: List[(Int, Char)] = List((1,a), (1,b), (1,c), (1,d), (1,e), (2,a), (2,b), (2,c), (2,d), (2,e), (3,a), (3,b), (3,c), (3,d), (3,e), (4,a), (4,b), (4,c), (4,d), (4,e), (5,a), (5,b), (5,c), (5,d), (5,e))