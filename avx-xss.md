# AVX render test

MARKER-AVXGFC-1

<img src=x onerror="console.log('AVXGFC-XSS-img');document.title='AVXGFC-XSS'">

<svg onload="console.log('AVXGFC-XSS-svg')"><circle r=5></circle></svg>

<a href="javascript:console.log('AVXGFC-XSS-href')">jslink</a>

<details open ontoggle="console.log('AVXGFC-XSS-details')"><summary>d</summary>x</details>

<iframe srcdoc="<script>console.log('AVXGFC-XSS-iframe')</script>"></iframe>

<form action="https://example.com/avx"><input name=q value=avxform><button>go</button></form>

<style>body{background:#fee}</style>

[mdjs](javascript:console.log('AVXGFC-XSS-md'))
