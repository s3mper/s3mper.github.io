---
layout: post
comments: true

title: "[PHP] mysqli_real_escape_string 함수 사용법"
excerpt: "모의해킹 취업반 스터디 7기 3주차"

date: 2024-11-03
last_modified_at:

categories: [web]
tags: [web, php]
---

# mysqli real escape string 함수

## 목차

1. [Object-oriented style](#object-oriented-style)
2. [Procedural style](#procedural-style)
3. [예제](#예제)
4. [출처](#출처)

---

mysql과 connection할 때 string -> escape string으로 만들어준다

## Object-oriented style
`public mysqli::real_escape_string(string $string): string`

## Procedural style
`mysqli_real_escape_string(mysqli $mysql, string $string): string`

## 예제
```php
$mysqli = mysqli_connect("localhost", "user", "pw", "table");

$sentence = "Hi. How are you?";

$query = sprintf("INSERT INTO English (sentence) VALUE ('$s')", $sentence);
$result = mysqli_query($mysqli, $query);

$query = sprintf("INSERT INTO English (sentence) VALUE ('$s')", mysqli_real_escape_string($mysql, $sentence));
$result = mysqli_query($mysqli, $query);
```

## 출처
- PHP Docs. 「mysqli::real_escape_string」. [PHP Docs](https://www.php.net/manual/en/mysqli.real-escape-string.php)
- 서상혁. 「[PHP] mysqli_real_escape_string 사용법 / PHP 보안」. [Tistory](https://programming119.tistory.com/43)

<div class="obsidian-links" style="display: none;">

[\[PHP\] MySQL 연결하기: MySQLi와 PDO](2024-10-23-php-db-connection.md)
[\[Dreamhack\] php-reg 풀이](../../SECURITY/CTF/2026-01-31-php-reg.md)

</div>
