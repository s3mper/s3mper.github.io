---
layout: post
comments: true

title: "[PHP] ->와 => 연산자 차이"
excerpt: "모의해킹 취업반 스터디 7기 3주차"

date: 2024-11-03
last_modified_at: 2024-11-08

categories: [web]
tags: [web, php]
---

# -> 와 => 연산자

## 목차

1. [-> 연산자](#--연산자)
2. [`=>` 연산자](#-연산자)
3. [출처](#출처)

---

## -> 연산자
Object 연산자 `->`: Object 범위에서 객체의 메서드 및 속성에 엑세스할 때 사용  
A -> B일 때, A 객체의 구성원인 B에 접근한다

```php
class test {
    public $name = "";

    function set_name($name) {
        $this->name = $name;
        return $this;
    }

    function get_name() {
        echo $this->name;
    }
}


$obj = new test();
$obj -> name = "Hong Gildong";
$obj -> get_name();
```

## `=>` 연산자
`=>`: 배열의 키, 값을 할당할 때 사용한다

```php
$arr = array(
    "A" => 1,
    "B" => 2,
    "C" => 3,
    "D" => 4
    );
```

## 출처
- pjh445. 「-> 연산자 의미」. [네이버 블로그](https://blog.naver.com/pjh445/222140371310)
- withhsunny. 「-> 와 =>의 차이점」. [Tistory](https://withhsunny.tistory.com/63)
- PHP Docs. 「Objects」. [PHP Docs](https://www.php.net/manual/en/language.types.object.php)

<div class="obsidian-links" style="display: none;">

[\[PHP\] echo로 문자열 출력하기](2024-11-03-php-echo.md)

</div>
