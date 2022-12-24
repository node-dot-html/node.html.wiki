Welcome to the node.html wiki!
# 변수 및 자료형
&lt;input&gt; 태그를 선언하면 변수가 만들어집니다.

value attribute에 값을 넣으면 변수에 값이 할당됩니다.

변수이름은 id attribute에 값을 넣어서 지정합니다. 동일한 변수이름을 같은 블록 내에 작성하면 error가 납니다.

상수를 지정하기 위해서는 &lt;input&gt; 태그에 readonly attribute를 추가하면 됩니다.

### 자료형

- 숫자형 : type attribute를 number 로 설정하면 숫자형 변수가 선언됩니다. 숫자는 기본적으로 실수형입니다.
- 문자열 : type attribute를 text 로 설정하면 숫자형 변수가 선언됩니다.
- 리스트 : &lt;ol&gt; 태그를 사용해서 리스트를 선언합니다. 리스트의 아이템은 &lt;li&gt;로 지정합니다.
- 딕셔너리 : &lt;ul&gt; 태그를 사용해서 딕셔너리를 선언합니다. 딕셔너리의 아이템은 &lt;li&gt;로 지정합니다. 


### 변수의 사용
&lt;var&gt;변수이름&lt;/var&gt; 으로 사용합니다.

예시 

&lt;article&gt;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&lt;var&gt;sum&lt;/var&gt; = &lt;var&gt;value1&lt;/var&gt; + &lt;var&gt;value2&lt;/var&gt;<br>
&lt;/article&gt;

# 블록
&lt;div&gt; 태그를 선언하여 블록을 생성합니다. 블록은 세가지 타입이 있습니다. 이 타입은 class attribute로 지정합니다.
1. if-else
2. for
3. function

## if-else
### if
&lt;div class="if"&gt; 로 지정하면 if 조건문을 만들 수 있습니다.

div onload attribute에 조건문을 씁니다. &lt;div class="if" onload="5 &gt; 3"&gt;

### else
&lt;div class="else"&gt; 로 지정하면 else 조건문을 만들 수 있습니다.

### else if
&lt;div class="else if"&gt; 로 지정하면 else if 조건문을 만들 수 있습니다.

div onload attribute에 조건문을 씁니다.

## for
&lt;div class="for"&gt; 로 지정하면 for 반복문을 만들 수 있습니다. 

onload attribute에 조건문을 씁니다. &lt;div class="for" onload="5 &gt; 3"&gt;

onload attribute에 "true"가 있으면 무한루프입니다. &lt;div class="for" onload="5 &gt; 3"&gt;

### for each
tabindex  attribute에 list이름을 쓰면 for each와 같은 효과를 줍니다.

data-index attribute에 index 변수 이름을 씁니다.

data-value attribute에 value 변수 이름을 씁니다.

## function

&lt;div class="function"&gt; 로 지정하면 function을 만들 수 있습니다.

### parameter
&lt;div class="function"&gt; tag 내부에 가장 처음 나오는 &lt;param&gt; tag는 매개변수가 됩니다. 단 &lt;param&gt; tag위에는 &lt;param&gt; tag 외에 아무것도 있으면 안됩니다.

예) 

&lt;div class="function" name="func1"&gt;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&lt;param name="param1"&gt;&lt;input type="number" value="0"/&gt;&lt;/param&gt;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&lt;param name="param1"&gt;&lt;input type="text" value="default"/&gt;&lt;/param&gt;

### return
div 블록에서 &lt;output for="value"&gt; 를 하면 for에 해당되는 값이 리턴이 됩니다.

## article
예약되어 있는 태그를 제외한 실행문은 article 태그를 사용합니다.

## p
콘솔에 프린트를 합니다.