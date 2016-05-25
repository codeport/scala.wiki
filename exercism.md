## 2016-05-25
### hello world - 김태완 
```scala
class Anagram(word:String) {
  def matches(words:Seq[String]):Seq[String] = {
    val lowerWord = word.toLowerCase
    words.filterNot(_.toLowerCase == lowerWord).filter(_.toLowerCase.sorted==lowerWord.sorted)
  }
}
```
