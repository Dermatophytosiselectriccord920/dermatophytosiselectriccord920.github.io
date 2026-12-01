---
layout: page
title: 検索
permalink: /search/
---

<label for="diary-query">日記のタイトル・本文を検索</label>
<input id="diary-query" type="search" placeholder="キーワードを入力">
<p id="diary-search-status" role="status"></p>

<ul id="diary-search-results">
{% for post in site.posts %}
  <li data-body="{{ post.content | markdownify | strip_html | normalize_whitespace | escape_once }}">
    <time datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: '%Y-%m-%d' }}</time>
    <a href="{{ post.url | relative_url | escape }}">{{ post.title | escape }}</a>
  </li>
{% endfor %}
</ul>

<noscript>検索にはJavaScriptが必要です。記事一覧から日記を開けます。</noscript>

<script>
  (() => {
    const input = document.getElementById("diary-query");
    const status = document.getElementById("diary-search-status");
    const normalize = (value) => value.normalize("NFKC").toLowerCase().replace(/\s+/g, " ");
    const entries = Array.from(document.querySelectorAll("#diary-search-results > li"), (row) => ({
      row,
      text: normalize(row.textContent + " " + row.dataset.body)
    }));

    const search = () => {
      const query = normalize(input.value).trim();
      let count = 0;
      for (const { row, text } of entries) {
        const matches = text.includes(query);
        row.hidden = !matches;
        if (matches) count++;
      }
      status.textContent = query ? count + "件見つかりました" : entries.length + "件の日記";
    };

    input.addEventListener("input", search);
    search();
  })();
</script>
