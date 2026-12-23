---
layout: post
comments: true

title: "[JavaScript] 자바스크립트로 웹페이지 리디렉션하기"
excerpt: "모의해킹 취업반 스터디 7기 11주차"

date: 2024-12-26
last_modified_at:

categories: [javascript]
tags: [web, js]
---

<!-- markdownlint-disable MD025 -->

# Page Redirect

## 목차

1. [출처](#출처)

---

JS를 이용해 다른 웹페이지로 리다이렉트하는 방법이다.  
보통 `location.href`나 `location.replace`를 사용한다.  

```js
// Stimulate a Mouse Click 1
location.href = "example.com"; // 뒤로 가기 가능

// Stimulate a Mouse Click 2
location.assign("example.com"); // 뒤로 가기 가능

// Stimulate an HTTP Redirect
location.replace("example.com"); // 뒤로 가기 불가능
```

**`replace`는 웹페이지 기록에서 현재 문서의 URL을 지우기 때문에 이전 페이지로 뒤로가기가 불가능하다.**

---

## 출처

- W3Schools. 「How TO - Redirect to Another Webpage」. [W3Schools](https://www.w3schools.com/howto/howto_js_redirect_webpage.asp)
- Geeksforgeeks. 「How to Redirect to Another Webpage using JavaScript?」. [Geeksforgeeks](https://www.geeksforgeeks.org/how-to-redirect-to-another-webpage-using-javascript/)
- Semrush. 「JavaScript Redirect: How to Redirect to a New URL」. [Semrush](https://www.semrush.com/blog/javascript-redirect/)

<div class="obsidian-links" style="display: none;">

[\[JavaScript\] 자바스크립트로 DOM 요소에 접근하고 조작하기](2024-12-26-js-dom-handle.md)

</div>
