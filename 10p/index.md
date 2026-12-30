---
layout: app
lang: ko
title: 10p — 매일 조금씩 읽는 독서 기록
permalink: /10p/
description: 많이 읽지 않아도 괜찮아요. 오늘 읽은 만큼 기록하는 독서 앱, 10p.
og_title: 10p
og_description: 많이 읽지 않아도 괜찮아요. 오늘 읽은 만큼 기록해 보세요.
og_icon: /10p/icon.png
sitemap: true
head: |
  <script>
    // 휴대폰에서는 페이지를 보여주지 않고 바로 스토어로 보낸다(예전 Dynamic Links와 같은 동작).
    // PC이거나 이동이 막히면 아래 안내 페이지가 그대로 보인다.
    (function () {
      var ua = navigator.userAgent || "";
      var isIOS = /iPhone|iPad|iPod/.test(ua) || (/Macintosh/.test(ua) && navigator.maxTouchPoints > 1);
      var isAndroid = /Android/.test(ua);
      if (location.search.indexOf("stay") !== -1) return; // 미리보기용: ?stay
      if (isIOS) location.replace("https://apps.apple.com/app/id1671311718");
      else if (isAndroid) location.replace("https://play.google.com/store/apps/details?id=io.hevinxx.one_o_p");
    })();
  </script>
---

많이 읽지 않아도 괜찮아요. 오늘 읽은 만큼 기록해 보세요.

조금씩, 매일 이어 가는 독서 기록.

[@10p.read](https://www.instagram.com/10p.read/)
