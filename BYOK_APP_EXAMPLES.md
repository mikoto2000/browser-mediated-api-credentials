# BYOK アプリ実例集（Mederium 以外）

> **English summary:** A survey (2026-11-30) of 10 real-world BYOK
> (bring-your-own-key) apps, based on primary sources, supporting the
> [Browser-Mediated API Credentials explainer](explainer.en.md). Seven
> apps store the user's key in the browser or on the user's device
> (three of them purely browser-based: TypingMind, big-AGI,
> BetterChatGPT); big-AGI's official documentation explicitly states
> that keys are stored in plaintext in local storage. The main body of
> this document is in Japanese.

- 目的: Explainer「Browser-Mediated API Credentials」（`explainer.ja.md`）の裏付けとして、利用者が自分の API キーを持ち込む（BYOK）Web アプリ／ブラウザで動くアプリの実例を集めたもの。
- 調査日: 2026-11-30
- 方針: 各実例は公式ドキュメント・公式サイト・公式リポジトリ等の一次情報で「自分の API キーが使えること」と「キーの保存場所・経由方式」を確認し、出典 URL を付けた。一次情報で確認できない点は「未確認」と明記し、断定していない。
- 分類:
  - **A** = ブラウザ完結／キーがブラウザ内（または利用者の端末内）に保存される
  - **B** = 自前ホスト型（利用者が自分のサーバーにデプロイしてキーを設定する）
  - **C** = サービス側サーバーがキーを預かる／経由する

## 要約

- **A 分類（キーがブラウザ内・端末内に保存される例）は 7 件**確認できた（うち純粋なブラウザ完結は TypingMind、big-AGI、BetterChatGPT の 3 件。LobeHub と NextChat はモード・形態により B/C の性質を併せ持つハイブリッド、Chatbox と Obsidian Copilot はデスクトップ／モバイルアプリを含む「端末内保存」型）。
- B 分類は 3 件（SillyTavern、LibreChat、Open WebUI）。ただし Open WebUI は
  セカンドオピニオン（2026-11-30）でブラウザ直接接続機能（Direct Connections）の
  存在が指摘され、検証の結果 A／B 両分類に修正した（§10）。
- 合計 10 件を収録。別途、一次情報で保存場所を確認できなかった候補 3 件を「未確認」として分離した。
- Explainer の観点で特に重要な観察:
  1. **キーがブラウザの local storage に平文で保存されている実例が公式ドキュメント付きで存在する**（big-AGI は公式ドキュメントが「local storage に平文、`app-models` という名前で保存」と明言している）。
  2. **CORS の制約でブラウザから直接呼べないプロバイダについては、自社サーバー経由に倒す実装が一般的**（big-AGI の Direct Connection 以外の経路、LobeHub のデフォルト経路）。つまり「キーを JS に渡さずブラウザが仲介する」仕組みがない現状では、アプリは「平文保存＋直接呼び出し」か「サーバー経由」の二択を迫られている。
  3. **ホスト環境が提供する安全な保存先（OS キーチェーン）へ移行する動きがある**（Obsidian Copilot が API キーの保存先をプラグイン設定ファイルから Obsidian の Keychain へ移行）。ブラウザが同等の仲介・保存を提供する提案の先例として使える。

---

## A 分類（ブラウザ内・端末内にキーが保存される）

### 1. TypingMind

- **種別**: A（ブラウザ完結）
- **BYOK の根拠**: 公式ドキュメント FAQ に「自分の API キーを使って OpenAI、Anthropic Claude 等の AI API に直接接続する」と明記。キーがなければ使えず、TypingMind 自体は API クレジットを販売していない。
- **保存・経由方式**: 公式 FAQ の原文要約 — 「TypingMind はバックエンドサーバーを持たない静的 Web アプリ。API キーはブラウザの local storage に保存され、TypingMind のサーバーには決して送られない。すべての API リクエストはブラウザから AI プロバイダのサーバーへ直接行く」。任意でパスワードによる AES 暗号化も提供。例外として、任意 opt-in の Cloud Sync を有効にした場合は同期対象になる。
- **出典**: https://docs.typingmind.com/general-faqs
- **Explainer での使いどころ**: 「運営者サーバーを持たない Web アプリが、利用者のキーでプロバイダを直接呼ぶ」という Explainer の中心ユースケースそのものの実在例。静的ホスティング版のセルフホスト配布もあり、Mederium Web 版の提供形態（ブラウザ完結・Local-first・BYOK）に最も近い先行例。

### 2. big-AGI

- **種別**: A（Direct Connection 時）。ただし非 Direct Connection 時は big-AGI のサーバーを経由するハイブリッド（経由時は C 的性質。公式 Terms によれば経由時にキーを保存・ログしないとされる）
- **BYOK の根拠**: 公式ドキュメント・公式 Terms ともに BYOK モデルを明記し、利用者が自分のプロバイダの API キーを入力して使う。
- **保存・経由方式**: 公式ドキュメント「Key storage」ページが明言 — 「キーはこのブラウザの local storage に**平文**で、`app-models` という名前で保存される。開発者ツールを開けば 10 秒で読める」。Direct Connection を有効にするとブラウザが AI サービスを直接呼ぶ（CORS を許可するプロバイダのみ）。それ以外の経路では big-AGI のエッジサーバーがリクエストを中継する。
- **出典**: https://big-agi.com/docs/key-storage ／ https://big-agi.com/terms
- **Explainer での使いどころ**: 2 点ある。第一に、「キーが local storage に平文で置かれ、ページ上の JS から丸見えである」という現状を、アプリ自身の公式ドキュメントが認めている最有力の証拠 — Explainer の動機付け（非抽出型の資格情報委譲が必要な理由）に直結する。第二に、CORS で直接呼べない場合にサーバー中継へ倒れる設計は、Provider Descriptor でプロバイダ側がブラウザ直接呼び出しを宣言できるようにする提案の必要性を裏付ける。

### 3. BetterChatGPT

- **種別**: A（静的 Web アプリ）
- **BYOK の根拠**: 公式リポジトリ README の Usage に「API メニューに自分の OpenAI API Key を入力する」と明記。
- **保存・経由方式**: README に「チャットは local storage に自動保存」とあり、GitHub Pages 等への静的ホスティング手順が公式に示されているバックエンドを持たないフロントエンドアプリ。ただし**キー自体の保存先については README の範囲では明示を確認できなかった（未確認）**。バックエンドが存在しない構成のため、キーが運営者サーバーに保存される余地はない。
- **出典**: https://github.com/ztjhz/BetterChatGPT
- **Explainer での使いどころ**: OSS の静的 Web アプリでも BYOK が成立している例。個人開発・小規模 OSS がサーバーを持たずに BYOK を提供する形態の裏付けになる（Mederium と同じ立場の開発者像）。

### 4. LobeChat / LobeHub

- **種別**: A／B ハイブリッド（モードによる）
- **BYOK の根拠**: 公式ドキュメントのプロバイダ別ページで、設定画面（App Settings → AI Providers）から利用者自身の API キーを入力する方式が案内されている。
- **保存・経由方式**: 「Client Request Mode」を有効にするとブラウザからプロバイダへ直接リクエストする（公式ドキュメントの vLLM／LM Studio 等のページでこのモードの有効化が案内されている）。デフォルトでは LobeHub のサーバー側を経由する。自前ホスト時はサーバー環境変数にキーを置く B 形態もある。**クライアントモード時のキーの保存場所（ブラウザ内ストレージ）の公式明示は確認できなかった（未確認）**。
- **出典**: https://lobehub.com/docs/usage/providers/meta （プロバイダ設定ページの一例）。
  **注意（2026-11-30 セカンドオピニオンを受けて確認）**: この Meta ページには
  「Requests go through the LobeHub server. Direct browser requests are disabled
  for this provider.」とあり、サーバー仲介の証拠にはなるが、ブラウザ直接接続の
  証拠としては使えない。Client Request Mode の根拠は vLLM／LM Studio 等の
  別プロバイダページ側に求める必要があり、引用先の差し替えが課題として残る
- **Explainer での使いどころ**: 「ブラウザ直接」と「サーバー経由」を利用者がモード切替で選ぶ設計の実例。直接接続が CORS 等で失敗するとサーバー経由に戻す運用が前提になっており、ブラウザ仲介の標準化があればこの切替自体が不要になる、という論点の裏付けになる。

### 5. NextChat（旧 ChatGPT-Next-Web）

- **種別**: A（キーの保存）／B（提供形態）ハイブリッド
- **BYOK の根拠**: 公式リポジトリ README に、デプロイ時に環境変数 `OPENAI_API_KEY` 等へ自分のキーを設定する方式が中心として記載されている。加えて `HIDE_USER_API_KEY`（利用者によるキー入力を隠す）という環境変数の存在から、設定画面で利用者自身がキーを入力する使い方も公式に想定されていることが分かる。
- **保存・経由方式**: README の Features に「Privacy first, all data is stored locally in the browser」と明記。主形態は自前デプロイ（Vercel／Docker）で、サーバー側環境変数のキーを使う B 形態。利用者が入力したキーの保存はブラウザ側。
- **出典**: https://github.com/chatgptnextweb/nextchat
- **Explainer での使いどころ**: 「全データをブラウザに保存する」と謳う人気 OSS でも、キーの扱いはブラウザ保存かサーバー環境変数の二択しかない現状の例。スター数規模の大きい OSS で BYOK 需要自体の大きさを示す材料にもなる。

### 6. Chatbox

- **種別**: A 相当（端末内保存。デスクトップ／モバイル／Web 版がある）
- **BYOK の根拠**: 公式ユーザーガイドに「API Keys stored locally: Your API Keys are not sent to our servers（API キーはローカルに保存され、当社のサーバーには送られない）」と明記。利用者が各プロバイダで取得した自分のキーを設定して使う。
- **保存・経由方式**: 公式ガイドの保存先一覧はネイティブアプリ（Windows／macOS／Linux／iOS／Android）の端末内パスが中心。Web 版も提供されているが、Web 版での保存方式の切り分けは公式ガイドの範囲では未確認。
- **出典**: https://chatboxai.app/en/guide/faq/data-storage
- **Explainer での使いどころ**: 商用サービスが「キーは端末から出ない」ことを公式の売り文句にしている例。BYOK における「キーを預からない」ことが利用者への訴求点になっている市場の証拠。

### 7. Copilot for Obsidian（Obsidian プラグイン）

- **種別**: A 相当（ブラウザではなくデスクトップアプリ内プラグイン。キーは端末内保存）
- **BYOK の根拠**: 公式リポジトリ README に「Bring your own key: Settings → Copilot → BYOK でクラウド／ローカル／OpenAI 互換プロバイダを追加できる」と明記。旧 README では「Use your own API key (stored locally)」とも書かれていた。
- **保存・経由方式**: 現行 README によれば「キーはこの端末の Obsidian Keychain に保存され、Vault の `data.json` には入らない」。旧来はプラグイン設定ファイル（平文に近い形）に保存されていたものが、ホストアプリ（Obsidian）が提供するキーチェーン保存へ移行した。
- **出典**: https://github.com/logancyang/obsidian-copilot/blob/master/README.md
- **Explainer での使いどころ**: ブラウザの話ではないが、「アプリ JS が直接触れる設定ファイル」から「ホスト環境が管理する安全な保存先」へキーを移す動きの実例。ブラウザが資格情報の保持と仲介を引き受ける提案（Credential Management API 拡張の方向性）と同型の先例として引用できる。

---

## B 分類（自前ホスト型）

### 8. SillyTavern

- **種別**: B（自分の PC 等で動かす Node サーバー＋ブラウザ UI）
- **BYOK の根拠**: 公式リポジトリ README に、各種プロバイダの自分の API キーを設定して使うことが記載されている。
- **保存・経由方式**: 公式 README によれば、API キーはサーバーディレクトリ内の `secrets.json` に保存され、デフォルトではフロントエンドに露出しない。ブラウザは自分のサーバーとだけ通信し、プロバイダへのリクエストはサーバーが中継する。
- **出典**: https://github.com/SillyTavern/SillyTavern
- **Explainer での使いどころ**: 「キーをブラウザに置きたくない」という需要が、利用者にサーバー運用を強いる形で解決されている例。Explainer の提案は、この層（サーバーを持てない／持ちたくない Web アプリ利用者）にブラウザ完結の選択肢を与えるものだ、という対比に使える。なお第三者テンプレート等に「ブラウザ local storage に保存」という説明が見られるが、公式 README と矛盾するため採用しなかった。

### 9. LibreChat

- **種別**: B（自前ホスト前提。他者が運営するインスタンスでは C 的性質も持つ）
- **BYOK の根拠**: 公式ドキュメントに `OPENAI_API_KEY=user_provided` の設定が記載され、この場合各ユーザーが UI から自分のキーを入力できる。
- **保存・経由方式**: 公式ドキュメントによれば、ユーザーが入力したキーは暗号化されて**サーバー側にユーザーアカウントへ紐づけて保存**される。自分のサーバーにホストする限り自分の管理下だが、他者のインスタンスを使う場合はキーを運営者に預ける形になる。
- **出典**: https://www.librechat.ai/docs/configuration/pre_configured_ai/openai
- **Explainer での使いどころ**: マルチユーザー対応のために「サーバーがキーを暗号化して預かる」設計へ倒れた例。ブラウザ仲介があれば、マルチユーザー Web アプリでもサーバーにキーを預けずに済む、という論点の裏付けになる。

### 10. Open WebUI

- **種別**: A／B（2026-11-30 セカンドオピニオンを受けて修正。初回調査では
  Direct Connections を見落とし B のみとしていた）
- **BYOK の根拠**: 通常方式は、公式ドキュメントで接続先プロバイダの
  `OPENAI_API_KEY` をデプロイ時の Secret／環境変数として設定する手順。
  加えて **Direct Connections**（実験的機能、管理者が有効化）では、
  推論リクエストについてバックエンドをバイパスし、利用者自身の API キーで
  ブラウザからプロバイダへ直接接続する。キーはブラウザの local storage に
  保存され、プロバイダ側の CORS 対応が必要と公式ドキュメントに明記されている。
- **保存・経由方式**: 通常方式はサーバー環境変数／Secret＋サーバー中継（B）。
  Direct Connections はブラウザ内 local storage 保存＋直接接続（A）。
- **出典**: https://docs.openwebui.com/deployment/kubernetes/ 、
  https://docs.openwebui.com/features/chat-conversations/direct-connections/
  （2026-11-30 に当該ページを直接開いて確認済み）
- **Explainer での使いどころ**: バックエンドを持つアプリでありながら、
  利用者のキーをサーバーに預けない方式を公式機能として提供している例。
  本提案の需要が Local-first アプリに限定されないことの裏付けになる。
  主要3事例（big-AGI、TypingMind、Open WebUI）の一つ。

---

## 未確認（一次情報で保存場所を確認できなかった候補）

以下は BYOK 自体は確認できた／存在は知られているが、「キーの保存場所」を一次情報で確認できなかったため、本文の実例には含めなかった。

- **ChatHub**: 公式 Learning Center（https://doc.chathub.gg/custom-chatbots/openai ）で自分の OpenAI API キーを取得して使う手順は確認できたが、キーの保存場所の公式明示は見つからなかった。
- **RisuAI**: Web 版・デスクトップ版があり BYOK 対応だが、Web 版でのキーの経由方式（ブラウザ直接か自社サーバー経由か）について公式ドキュメントでの明示を確認できなかった。第三者ドキュメントには「Web 版は自社サーバー経由」との記述があるが、一次情報ではないため断定しない。
- **Chatbot UI**: 旧版（v1 系）は会話とキーがブラウザ local storage に保存される設計だったとされるが、裏付けが第三者情報に限られた。現行 2.0 は Supabase＋環境変数キーで B 形態寄りであり、バージョンで方式が異なるため、切り分けての引用には追加の裏取りが必要。

---

## まとめ（Explainer への引用のしかた）

- 「BYOK Web アプリは既に多数存在し、TypingMind のような静的 Web アプリから、LobeHub／NextChat のような大規模 OSS まで広がっている」ことの裏付けとして A 分類 7 件が使える。
- 「現状のキーは local storage の平文保存（big-AGI 公式ドキュメントが明言）か、サーバーへの預託・中継（LibreChat、big-AGI の非 Direct 経路、LobeHub のデフォルト経路）の二択であり、JS にキーを渡さずブラウザが仲介する選択肢は存在しない」ことが、本実例集の一貫した観察である。
- 「ホスト環境が提供する安全な保存先への移行」（Obsidian Copilot の Keychain 化）は、ブラウザ側に同等の仕組みを求める提案の方向性が、隣接領域では既に起きていることの傍証になる。
