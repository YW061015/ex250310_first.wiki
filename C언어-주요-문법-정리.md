<html>
<body>
<!--StartFragment--><html><head></head><body><p>C 언어의 주요 문법을 정리해줄게.</p>
<hr>
<h2><strong>1. 기본 문법</strong></h2>
<h3>1.1. 주석 (Comments)</h3>
<pre><code class="language-c">// 한 줄 주석
/* 여러 줄
   주석 */
</code></pre>
<h3>1.2. <code inline="">#include</code> 지시어</h3>
<pre><code class="language-c">#include &lt;stdio.h&gt;  // 표준 입출력 라이브러리 포함
</code></pre>
<h3>1.3. <code inline="">main()</code> 함수</h3>
<pre><code class="language-c">int main() {
    printf("Hello, World!\n");
    return 0;
}
</code></pre>
<hr>
<h2><strong>2. 데이터 타입과 변수</strong></h2>
<h3>2.1. 기본 데이터 타입</h3>

타입 | 설명 | 크기(일반적인 경우)
-- | -- | --
char | 문자형 | 1바이트
int | 정수형 | 4바이트
float | 실수형 | 4바이트
double | 배정도 실수형 | 8바이트


<h3>2.2. 변수 선언 및 초기화</h3>
<pre><code class="language-c">int a = 10;
char ch = 'A';
float pi = 3.14;
double d = 10.25;
</code></pre>
<h3>2.3. <code inline="">const</code> (상수)</h3>
<pre><code class="language-c">const int MAX = 100;
</code></pre>
<hr>
<h2><strong>3. 연산자</strong></h2>
<h3>3.1. 산술 연산자</h3>
<pre><code class="language-c">+  -  *  /  %  // 더하기, 빼기, 곱하기, 나누기, 나머지
</code></pre>
<pre><code class="language-c">int a = 10, b = 3;
printf("%d\n", a % b);  // 결과: 1
</code></pre>
<h3>3.2. 비교 연산자</h3>
<pre><code class="language-c">==  !=  &gt;  &lt;  &gt;=  &lt;=
</code></pre>
<h3>3.3. 논리 연산자</h3>
<pre><code class="language-c">&amp;&amp; (AND), || (OR), ! (NOT)
</code></pre>
<h3>3.4. 증감 연산자</h3>
<pre><code class="language-c">i++  (후위 증가),  ++i (전위 증가)
</code></pre>
<hr>
<h2><strong>4. 제어문</strong></h2>
<h3>4.1. 조건문 (if, else)</h3>
<pre><code class="language-c">if (조건) {
    // 실행 코드
} else if (다른 조건) {
    // 실행 코드
} else {
    // 실행 코드
}
</code></pre>
<h3>4.2. switch문</h3>
<pre><code class="language-c">switch (변수) {
    case 값1:
        // 실행 코드
        break;
    case 값2:
        // 실행 코드
        break;
    default:
        // 실행 코드
}
</code></pre>
<h3>4.3. 반복문 (for, while, do-while)</h3>
<pre><code class="language-c">// for문
for (int i = 0; i &lt; 5; i++) {
    printf("%d\n", i);
}

// while문
int i = 0;
while (i &lt; 5) {
    printf("%d\n", i);
    i++;
}

// do-while문
int j = 0;
do {
    printf("%d\n", j);
    j++;
} while (j &lt; 5);
</code></pre>
<hr>
<h2><strong>5. 배열과 문자열</strong></h2>
<h3>5.1. 배열 선언 및 초기화</h3>
<pre><code class="language-c">int arr[5] = {1, 2, 3, 4, 5};
char str[] = "Hello";
</code></pre>
<h3>5.2. 문자열 다루기 (<code inline="">#include &lt;string.h&gt;</code>)</h3>
<pre><code class="language-c">char str1[10] = "Hello";
char str2[10];

strcpy(str2, str1);  // 문자열 복사
printf("%s\n", str2);  // 결과: Hello

printf("%d\n", strlen(str1));  // 문자열 길이 출력
</code></pre>
<hr>
<h2><strong>6. 함수</strong></h2>
<h3>6.1. 함수 선언과 호출</h3>
<pre><code class="language-c">int add(int a, int b) {  // 함수 정의
    return a + b;
}

int main() {
    int result = add(3, 4);  // 함수 호출
    printf("%d\n", result);  // 결과: 7
    return 0;
}
</code></pre>
<h3>6.2. 함수의 매개변수 전달 방식</h3>
<ul>
<li><strong>값에 의한 전달 (Call by Value)</strong><br>
→ 변수의 복사본이 함수로 전달됨</li>
<li><strong>주소에 의한 전달 (Call by Reference)</strong><br>
→ 포인터를 사용하여 원본 값을 변경할 수 있음</li>
</ul>
<pre><code class="language-c">void changeValue(int *p) {
    *p = 10;  // 포인터를 사용한 값 변경
}

int main() {
    int num = 5;
    changeValue(&amp;num);
    printf("%d\n", num);  // 결과: 10
    return 0;
}
</code></pre>
<hr>
<h2><strong>7. 포인터</strong></h2>
<h3>7.1. 포인터 기본</h3>
<pre><code class="language-c">int a = 10;
int *p = &amp;a;  // 변수 a의 주소를 포인터 p에 저장
printf("%d\n", *p);  // 결과: 10
</code></pre>
<h3>7.2. 배열과 포인터</h3>
<pre><code class="language-c">int arr[3] = {1, 2, 3};
int *p = arr;  // 배열 이름은 첫 번째 요소의 주소

printf("%d\n", *(p + 1));  // 결과: 2
</code></pre>
<h3>7.3. 동적 메모리 할당 (<code inline="">malloc</code>, <code inline="">free</code>)</h3>
<pre><code class="language-c">#include &lt;stdlib.h&gt;

int *p = (int *)malloc(sizeof(int) * 5);  // 정수 5개 공간 할당
free(p);  // 메모리 해제
</code></pre>
<hr>
<h2><strong>8. 구조체와 공용체</strong></h2>
<h3>8.1. 구조체 (<code inline="">struct</code>)</h3>
<pre><code class="language-c">struct Person {
    char name[20];
    int age;
};

int main() {
    struct Person p1 = {"Alice", 25};
    printf("%s, %d\n", p1.name, p1.age);
    return 0;
}
</code></pre>
<h3>8.2. 공용체 (<code inline="">union</code>)</h3>
<pre><code class="language-c">union Data {
    int i;
    float f;
};

int main() {
    union Data d;
    d.i = 10;
    printf("%d\n", d.i);
    return 0;
}
</code></pre>
<hr>
<h2><strong>9. 파일 입출력</strong></h2>
<pre><code class="language-c">FILE *fp = fopen("test.txt", "w");  // 파일 열기
fprintf(fp, "Hello, File!\n");  // 파일에 쓰기
fclose(fp);  // 파일 닫기
</code></pre>
<hr>
<p>이 정도면 C 언어의 기본 문법을 정리한 거야. 더 궁금한 거 있으면 질문해 줘! 😊</p></body></html><!--EndFragment-->
</body>
</html>