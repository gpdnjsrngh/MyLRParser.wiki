# Class별 설명

## ActionTable
* Row: state number
* Column: terminal+’$’
* Entry value: shift/state or reduce/rule_number
### Field
String[][] actionTable;
### Method
* void insertAction(int r, int c, Action action);
* String getAction(int r, int c);

## GotoTable
* Row: state number
* Column: nonterminal
* Entry value: state number
### Field
int[][] gotoTable;
### Method
* void insertState(int r, int c, int state);
* String getState(int r, int c);

## MyStack
* value: state number, nonterminal, terminal
* top
* push()
* pop()
### Field
* int top;
* String value;
* List stack; // java.util 클래스 사용
* int size;
### Method
* MyStack();
* void push(String value);
* String pop();
* String peek();
* String elementAt(int i);
* Boolean isEmpty();
* int size();
* List getStack();

## Input
* 문자열
* 문자열 길이
* Current Index
### Field
* String input; // 입력 문자열
* int currIdx; // 현재 처리되는 입력값 index
* int iLen; // 입력 문자열의 길이
### Method
* Input(String input); // 생성자
* char getAInput(int idx);
* int getCurrIdx();
* int getiLen();
* boolean isEmpty(); // currIdx>=iLen  true
* void incCurrIdx(); // currIdx++

## Rule
* LHS 문자열
* RHS 문자열
* RHS 개수
### Field
* String LHS;
* String RHS;
* int nRHS;
### Method
* Rule(String lhs, String rhs);
* int getRHSLen();
* String getLHS();

## LRparser
* Input
* MyStack
* ActionTable
* GotoTable
* Rule[]
### Field
* MyStack stack;
* ActionTable actionTable;
* GotoTable gotoTable;
* Input input;
* Rule[] rules;
### Method
* LRparser(); //Rule 생성, 초기화
* void buildParsingTable(); // ActionTable과 GotoTable 생성, 초기화
* void setInput(Input input);
* void performParsing(int count); // Parsing 수행
* boolean isNonterminal(char c);
* void showStack(); // 스택 상태 출력
* void showInput(); // 입력 상태 출력