# Browser-Mediated API Credentials

利用者が持ち込んだ API キー（BYOK）を、ページの JavaScript に平文を渡さずに使うための、ブラウザ仲介の仕組みの提案です。

ブラウザがキーを保持し、API プロバイダが公開する記述で許可されたエンドポイント宛のリクエストにだけ認証を付与します。アプリに渡るのは秘密情報そのものではなく、制限された利用能力だけです（API 資格情報の非抽出型委譲 / Non-extractable Credential Delegation）。

現在は WICG への提案に向けた Explainer のドラフト段階です。**日本語でのレビューを歓迎します。Issue は日本語で構いません。**

## Documents

- Explainer（日本語）: [explainer.ja.md](explainer.ja.md)
- Explainer (English): [explainer.en.md](explainer.en.md)
- Q&A（日本語）: [QA.ja.md](QA.ja.md)
- Q&A (English): [QA.en.md](QA.en.md)
- [BYOK_APP_EXAMPLES.md](BYOK_APP_EXAMPLES.md): BYOK を扱う既存アプリ 10 件の調査（公式情報に基づく。本文は日本語、冒頭に英語要約）
- [PROVIDER_CORS_SURVEY.md](PROVIDER_CORS_SURVEY.md): 主要 LLM API プロバイダのブラウザ直接呼び出し（CORS）対応の実測調査（本文は日本語、冒頭に英語要約）

## Background

この提案は、デスクトップアプリ [Mederium](https://github.com/mikoto2000/Mederium) の開発で直面した制約 — ブラウザ上では利用者の API キーを安全に扱う手段がない — をきっかけに生まれました。同じ制約は BYOK 型の Web アプリ全般に存在します（BYOK_APP_EXAMPLES.md 参照）。
