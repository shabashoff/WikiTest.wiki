Welcome to the _W**ikiTest** wiki!_
# H1 
test
## H2 test
### H3 test
[Url test](https://www.google.com)
***
![Img test](https://www.ctclove.ru/upload/iblock/ed3/ed3f06615adace6dbff959b6d84b84ce.jpg)
***
`package contest903;`

`import java.util.Scanner;`

`public class a {`

    `private static boolean canOrNot(int x){`
        `if (x<0) return false;`
        `if (x==0) return true;`
        `if (canOrNot(x-7) || canOrNot(x-3)) return true;`
        `return false;`
    `}`

    `public static void main(String[] args) {`
        `Scanner scanner = new Scanner(System.in);`
        `int n = scanner.nextInt();`
        `int a ;`
        `for (int i = 0; i < n; i++) {`
            `a = scanner.nextInt();`
            `System.out.println(canOrNot(a) ? "YES" : "NO");`
        `}`
    `}`
`}`
***
* list 1
* list 2
* list 3
> Test blockquote
# Русский текст!