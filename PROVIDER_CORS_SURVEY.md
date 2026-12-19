# 主要 LLM API プロバイダのブラウザ直接呼び出し（CORS）対応調査

> **English summary:** A measurement survey (2026-11-30) of whether six
> major LLM API providers (OpenAI, Anthropic, Google Gemini, Mistral,
> Cohere, Groq) can be called directly from the browser at the CORS
> layer, supporting the
> [Browser-Mediated API Credentials explainer](explainer.en.md). All six
> returned CORS allow headers on preflight and unauthenticated error
> responses (Anthropic requires the
> `anthropic-dangerous-direct-browser-access: true` header); successful
> authenticated calls (200 responses, SSE streaming) were not verified.
> The main body of this document is in Japanese.

- 作成日: 2026-11-30
- 目的: Explainer「Browser-Mediated API Credentials」（`explainer.ja.md`）の
  証拠資料。主要 LLM API プロバイダについて、ブラウザから直接呼び出す
  前提（CORS）が現状どこまで成り立っているかを実測したもの。
- 状態: 調査メモ。有効な API キーを持たない範囲での測定であり、
  **認証付きの正常系（200 応答・SSE ストリーミング）の CORS は未検証**（§4 参照）。

## 1. 一覧表

凡例: 根拠種別は **公式明記**（公式ドキュメント／公式 SDK の記述）／
**実測**（本調査の curl 測定でヘッダを確認）／ **未確認** の3区分。
「可否」は CORS の層だけの判定で、キーの安全性や利用規約への適合は含まない。

| プロバイダ | 対象エンドポイント | ブラウザ直接可否（CORS層） | 条件 | 根拠種別 |
|---|---|---|---|---|
| OpenAI | `POST https://api.openai.com/v1/chat/completions` | 可（プリフライト成功、実レスポンスにも ACAO） | 特殊ヘッダなし。公式はブラウザ利用を非推奨 | 実測。公式明記は「非推奨」の側のみ |
| Anthropic | `POST https://api.anthropic.com/v1/messages` | 可（条件付き） | `anthropic-dangerous-direct-browser-access: true` ヘッダ必須。**ZDR／Compliance API 有効な組織はヘッダを付けても不可** | 公式明記＋実測 |
| Google (Gemini API) | `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent` | 可（プリフライト成功、実レスポンスにも ACAO） | 特殊ヘッダなし（キーは `x-goog-api-key` ヘッダ） | 実測＋公式 SDK 明記 |
| Mistral | `POST https://api.mistral.ai/v1/chat/completions` | 可（プリフライト成功） | 特殊ヘッダなし。ただし許可ヘッダは固定リスト（§3.4） | 実測のみ（公式明記は未確認） |
| Cohere | `POST https://api.cohere.com/v2/chat` | 可（プリフライト成功） | 特殊ヘッダなし。許可メソッドは POST のみ | 実測のみ（公式明記は未確認） |
| Groq | `POST https://api.groq.com/openai/v1/chat/completions` | 可（プリフライト成功） | 特殊ヘッダなし | 実測のみ（公式明記は未確認） |

重要な注意: **公式に CORS 対応を約束しているのは Anthropic のみ**（条件付き）。
Gemini は公式 SDK がブラウザ対応を明記するが、CORS ポリシー自体の保証ではない。
OpenAI・Mistral・Cohere・Groq は実測ではヘッダを返したが、公式の約束が
確認できていないため、**予告なく変わり得る前提**で設計すること。

## 2. 測定方法

- 2026-11-30（JST）に curl から、ブラウザのプリフライトを模した
  `OPTIONS` リクエストを送信した。
  `Origin: https://example.com`、
  `Access-Control-Request-Method: POST`、
  `Access-Control-Request-Headers:` には各プロバイダの認証ヘッダ等を指定。
- あわせて、認証なしの実リクエスト（GET／POST）を送り、エラー応答
  （401／403）に `Access-Control-Allow-Origin` が付くかを確認した
  （ブラウザでは、エラー応答に ACAO が無いと JS からステータスすら読めない）。
- API キーは持っていないため、有効なキーでの 200 応答・ストリーミング
  応答のヘッダは確認していない。限界の詳細は §4。

## 3. プロバイダ別詳細

### 3.1 OpenAI

- 実測（プリフライト）: `POST /v1/chat/completions` に対し 200。
  `Access-Control-Allow-Origin: https://example.com`（オリジンをエコー）、
  `Access-Control-Allow-Headers: authorization,content-type`、
  `Access-Control-Allow-Methods: GET, OPTIONS, POST`、`Max-Age: 86400`。
- 実測（実レスポンス）: キーなし `GET /v1/models` は 401 で、
  `Access-Control-Allow-Origin: *` が付いていた。エラー応答もブラウザから読める。
- 公式の立場: CORS 対応の公式明記は確認できなかった。一方、公式 JS SDK
  （openai-node）の README は「Web browsers: disabled by default to avoid
  exposing your secret API credentials」とし、ブラウザで使うには
  `dangerouslyAllowBrowser: true` の明示が必要。README は有効化が許容され
  得る例として社内ツール・スコープの小さいキー・開発用短期キーを挙げている。
  BYOK（キー自体が利用者本人のもの）はこの「開発者自身のキーを埋め込むな」
  という警告の対象とは性格が違うが、公式がブラウザ直接呼び出しを
  推奨しているわけではない点は設計メモに明記すべき。
- ZDR 等のプラン制約: ブラウザ呼び出しを止める ZDR 制約は未確認。

出典:
- 公式 SDK README: https://github.com/openai/openai-node
- API キー安全運用（SDK のエラー文から案内される公式ヘルプ）:
  https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety

### 3.2 Anthropic

- 公式明記: ブラウザからの直接リクエストは CORS リクエストであり、
  `anthropic-dangerous-direct-browser-access: true` ヘッダを含む場合にのみ
  受け付ける。TypeScript SDK では `dangerouslyAllowBrowser: true` を
  設定するとこのヘッダが送られる。公式ドキュメントの原則は
  「自前のバックエンドから呼べ」。
- プラン制約（公式明記）: **ZDR（zero data retention）有効な組織、および
  Compliance API が有効な組織は、ヘッダを付けてもブラウザから呼べない**。
  キーが有効でも 401 `authentication_error`
  （文面は `CORS requests are not allowed for this Organization` で始まる）
  が返る。他の組織・ワークスペース設定でも同様の効果があり得る。
  BYOK では「利用者の所属組織の設定で突然使えなくなる」ケースとして
  エラー表示の設計に含めること。
- 実測（プリフライト）: 上記ヘッダを `Access-Control-Request-Headers` に
  含めたプリフライトは 200 で、`Access-Control-Allow-Origin: *`、
  `Access-Control-Allow-Headers` に
  `content-type,x-api-key,anthropic-version,anthropic-dangerous-direct-browser-access`
  が含まれ、`Access-Control-Allow-Credentials: true`、`Max-Age: 7200`。
- 実測（注意点）: 上記ヘッダを **含めない** プリフライトでは 400 が返り、
  今回の測定では `Access-Control-Allow-Origin` が観測されなかった。
  「ヘッダなしではプリフライト段階で失敗する」挙動と解釈できるが、
  単一回の測定であり断定はしない（要再検証）。

出典:
- 公式ドキュメント（Authentication）:
  https://platform.claude.com/docs/en/manage-claude/authentication
- 公式ドキュメント（API and data retention、ZDR 節）:
  https://platform.claude.com/docs/en/manage-claude/api-and-data-retention

### 3.3 Google (Gemini API)

- 実測（プリフライト）: `POST /v1beta/models/gemini-2.0-flash:generateContent`
  （モデル名は測定時点の例）に対し 200。
  `Access-Control-Allow-Origin: https://example.com`（エコー）、
  `Access-Control-Allow-Headers: content-type,x-goog-api-key`、
  `Access-Control-Allow-Methods: DELETE,GET,HEAD,OPTIONS,PATCH,POST,PUT`、
  `Max-Age: 3600`。
- 実測（実レスポンス）: キーなし `GET /v1beta/models` は 403 で、
  `Access-Control-Allow-Origin: https://example.com` が付いていた。
- 公式 SDK: `@google/genai` の README は Gemini Developer API について
  「Browser: Supported, with an API key」と明記し、ブラウザでも初期化
  コードは同一とする。ただし同時に「API キーをクライアント側コードに
  露出させるな。本番ではサーバー側実装を使え」という注意書きがある。
  Vertex AI（Gemini Enterprise Agent Platform）側はブラウザ対応が
  Express mode（API キー利用時）のみで、`project`／`location` を使う
  構成はブラウザ非対応。本調査の対象は Developer API 側。
- キーの渡し方: `x-goog-api-key` ヘッダのほか URL クエリ `?key=` も
  あるが、設計メモ §4.3 の方針（URL にキーを載せない）に従い
  ヘッダ方式を使うこと。
- ZDR 等のプラン制約: ブラウザ呼び出しを止める制約は未確認。

出典:
- 公式 SDK ドキュメント: https://googleapis.github.io/js-genai/
- 公式 SDK パッケージ（README）: https://npm.io/package/@google/genai

### 3.4 Mistral

- 実測（プリフライト）: `POST /v1/chat/completions` に対し 200。
  `Access-Control-Allow-Origin: *`、
  `Access-Control-Allow-Methods: GET,HEAD,PUT,PATCH,POST,OPTIONS,DELETE`、
  `Max-Age: 3600`。
  `Access-Control-Allow-Headers` は固定リスト:
  `Authorization, Content-Type, User-Agent, Cache-Control, Keep-Alive,
  X-Mistral-User-Agent, X-External-Organization-Id, X-External-Workspace-Id`。
  **このリストに無いカスタムヘッダ（例: `X-Request-ID`）を付けると
  プリフライトが失敗し得る**ため、ブラウザから呼ぶ側は余分なヘッダを付けないこと。
- 公式明記: CORS 対応・ブラウザ利用についての公式ドキュメントの明記は
  本調査では確認できなかった（未確認）。公式 JS SDK
  （`@mistralai/mistralai`）のブラウザ対応スタンスも未確認。
- ZDR 等のプラン制約: 未確認。

出典（エンドポイントの根拠）:
- 公式 SDK パッケージ: https://npm.io/package/@mistralai/mistralai

### 3.5 Cohere

- 実測（プリフライト）: `POST /v2/chat` に対し 200。
  `Access-Control-Allow-Origin: *`、
  `Access-Control-Allow-Headers: Authorization, Content-Type`、
  `Access-Control-Allow-Methods: POST`（このエンドポイントは POST のみ）。
- 公式明記: CORS 対応・公式 SDK のブラウザ対応スタンスとも、
  本調査では確認できなかった（未確認）。
- ZDR 等のプラン制約: 未確認。

### 3.6 Groq

- 実測（プリフライト）: `POST /openai/v1/chat/completions` に対し
  204 No Content。`Access-Control-Allow-Origin: *`、
  `Access-Control-Allow-Headers: authorization,content-type`、
  `Access-Control-Allow-Methods: GET,HEAD,PUT,PATCH,POST,DELETE`。
- 公式明記: CORS 対応・公式 SDK のブラウザ対応スタンスとも、
  本調査では確認できなかった（未確認）。
  なお第三者記事には「Groq はブラウザから呼べない」という趣旨の
  記述も見られたが、本調査の実測（プリフライト成功）と食い違う。
  ポリシーが変わった可能性を含め、**実測は現時点の一断面**として扱うこと。
- ZDR 等のプラン制約: 未確認。

## 4. 実測の限界（未確認事項）

- **有効なキーでの正常系は全プロバイダ未検証。** 200 応答や SSE
  ストリーミング応答に ACAO が付くかは、キーなしでは確認できない。
  リリース前には、使い捨てキーで各プロバイダ1回ずつ実呼び出し
  （通常応答＋ストリーミング）を行い、本表を更新すること。
- 認証なし POST の実レスポンスについては、OpenAI（GET）と Gemini（GET）
  のみ ACAO を確認した。他プロバイダの POST エラー応答の ACAO は未確認。
- curl によるプリフライト再現はブラウザの挙動の近似である。実際の
  ブラウザでは、付けるヘッダの組み合わせ次第で結果が変わり得る
  （§3.4 の Mistral の例）。
- 測定は単一オリジン（`https://example.com`）・単一時点のもの。
  オリジン制限の有無（特定オリジンだけ許可する等）は、Anthropic・
  Mistral・Cohere・Groq が `*` を返した範囲では否定できるが、
  エコー型の OpenAI・Gemini については任意オリジンで同様に返すかは
  未検証（別オリジンでの再測が必要）。
- 公式明記が無いプロバイダの CORS は、プロバイダ都合で予告なく
  変わり得る。Tier 1 の対応可否は本表の「根拠種別」とセットで
  利用者に説明できる状態にしておくこと。

## 5. 設計メモへの反映提案（本ファイルでは未反映）

- MVP 対応候補は、根拠の強さ順に Anthropic（公式明記）／Gemini
  （公式 SDK 明記＋実測）／OpenAI（実測＋SDK フラグあり）。
  Mistral・Cohere・Groq は「実測のみ」を明示した上でベータ扱いが妥当。
- Anthropic の ZDR／Compliance API 組織の 401 は、キー誤りと誤認
  しやすい文面（`CORS requests are not allowed for this Organization`）
  なので、エラー表示で切り分けること。
