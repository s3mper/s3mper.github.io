---
layout: post
comments: true

title: "PHP에서 외부 파일 불러오기"
excerpt: "모의해킹 취업반 스터디 7기 2주차"

date: 2024-10-23
last_modified_at: 2025-02-25

categories: [php]
tags: [web]
redirect_from:
  - /PHP-Import/
guid: https://s3mper.github.io/PHP-Import/
---

# 외부 PHP 코드 import 하기

외부 php import 하기

```php
require_once('login_func.php');

function login1($userid, $userpass) {
    $crew_id = "admin";
    $crew_ps = "admin1234";

    if ($userid == $crew_id and $userpass == $crew_ps) {
        return $userid;
    }
    else return 0;
}
```

<div class="obsidian-links" style="display: none;">

[파일 인클루드 취약점의 원인과 동작 방식](../../../_posts/SECURITY/security-fundamentals/2025-02-06-file-include.md)

</div>
