---
layout: app
lang: en
title: Kurtain
permalink: /kurtain/app/
description: Covers Instagram Reels and the Explore feed. Search keeps working.
og_icon: /kurtain/app/icon.png
intro: true
bare: true
sitemap: true
head: |
  <script>
    // Android에서는 페이지를 보여 주지 않고 Play로 바로 보낸다. 미리보기: ?stay
    // 인스타그램 인앱 브라우저는 https Play 링크를 웹 페이지로 열기 때문에 market://로 Play 스토어 앱을 띄운다.
    // 그 밖의 브라우저(Chrome 등)는 https Play 링크를 Play 스토어 앱으로 넘긴다.
    (function () {
      var ua = navigator.userAgent || "";
      if (location.search.indexOf("stay") !== -1 || !/Android/.test(ua)) return;
      var web = "https://play.google.com/store/apps/details?id=io.hevinxx.kurtain";
      if (/Instagram/.test(ua)) {
        location.href = "market://details?id=io.hevinxx.kurtain";
        setTimeout(function () { if (!document.hidden) location.replace(web); }, 1500);
      } else {
        location.replace(web);
      }
    })();
  </script>
---
{%- assign kurtain = site.data.apps | where: 'id', 'kurtain' | first -%}
{%- assign ko = kurtain.ko -%}

Covers Instagram Reels and the Explore feed. Search keeps working.

<p id="note">Kurtain is not affiliated with, endorsed by, or sponsored by Instagram or Meta.</p>

<script>
  if (/^ko\b/i.test(navigator.language || "")) {
    document.documentElement.lang = "ko";
    document.querySelector(".lead p").textContent = "인스타그램 릴스와 탐색 피드를 가립니다. 검색은 그대로 씁니다.";
    document.querySelector(".strike a").textContent = "Google Play에서 받기";
    document.getElementById("note").textContent = "Kurtain은 Instagram 또는 Meta와 제휴하거나 그 승인을 받은 앱이 아닙니다.";
    document.querySelector(".line").textContent = {{ ko.line | jsonify }};
    var home = document.querySelector(".home");
    home.textContent = {{ site.data.home.ko.studio | jsonify }};
    home.href = "/";
  }
</script>
