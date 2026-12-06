# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1EZRWPKEN1UH8
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T01:03:02.339000+00:00 2026/12/05/[$LATEST]59b727f219c249038978208d419e73e3 Using model: us.amazon.nova-lite-v1:0
2026-12-05T01:03:03.167000+00:00 2026/12/05/[$LATEST]59b727f219c249038978208d419e73e3 Bedrock response: {"output": {"message": {"content": [{"text": "Good morning! How can I assist you today? If you have any questions or need help with something, feel free to let me know. Whether it's information, advice, or just a chat, I'm here to help."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 49, "totalTokens": 52, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T01:03:03.180000+00:00 2026/12/05/[$LATEST]59b727f219c249038978208d419e73e3 REPORT RequestId: a29bb78a-5122-4107-a06b-38c1277ba906	Duration: 2750.91 ms	Billed Duration: 3139 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 388.06 ms
```

- 気づき・疑問：
  - 気づき：API Gateway の URL をブラウザで直接開くと `Missing Authentication Token` で入れず、curl でも 401 が返った。Cognito でログインしてトークンを取らないと API Gateway を通れず、Lambda まで届かないことが実感できた。
  - 気づき：同じ会話を続けると、入力トークンが 3 → 61 → 484 → … → 3304 と、1 回ごとにほぼ一定ずつ増えた。毎回それまでの会話を全部送り直しているからで、会話全体の合計は回数の 2 乗のオーダーで増える。ただし 15 回目あたりから約 3000 で頭打ちになった。Lambda のコード（`MAX_HISTORY_MESSAGES = 20`）で、送る履歴を新しい 20 件までに制限しているためだとわかった。
  - 疑問：クラス全員がこのアプリを自由に使ったら、全体でどのくらいの料金がかかるのか。
  - 疑問：応答が ChatGPT や Gemini（Fast）より明らかに速く感じた。約 3 秒のうち、どこに何秒かかっているのか。なぜこんなに速いのか。
  - 疑問：Bedrock の Nova Lite がどういう AI モデルなのか（大きさ・性能・料金）。どこで調べられるのか。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2-1 / 発展2-2（③の切り戻しまで完了）
- やったこと：基礎の動作確認と月額試算、モデルを Nova Lite から Nova Micro に変える実装、Lambda の接続先を手元の PC の Ollama に変える発展1、Lambda のバージョンとエイリアス `live` で 10% だけ新しい版に流す発展2
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：Lambda のログで、`Using model: us.amazon.nova-lite-v1:0`、1 回目の質問は入力 3・出力 49 トークン、実行時間 約 2.7 秒（起動直後。起動済みなら約 0.7 秒）を確かめた。
  - 公開範囲：画面の URL（CloudFront）は誰でも開けるが、ログインできるのは `allowed_emails` のアドレスだけ（Create Account のタブはない）。API はログインのトークンがないと 401 で、Lambda まで届かない。
  - 構成：画面の配信 = CloudFront、画面ファイル = S3、認証 = Cognito、API の入口 = API Gateway（`aws_api_gateway_*`）、処理 = Lambda（`aws_lambda_function.chat`）、回答の生成 = Bedrock（`aws_iam_role_policy.chat_lambda_bedrock` で呼ぶ権限を付けている）、ログ = CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）。
  - 月額試算（仮定の積み上げ。単価は Bedrock の料金ページで要確認）：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回。1 回あたり入力 500・出力 150 トークンと仮定（会話を続けると入力が増える。ログでは、20 件の履歴で入力が約 3,000 で頭打ちになった）。Nova Lite の単価を入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークンとすると、入力 1,000 万 × 0.06 + 出力 300 万 × 0.24 = $0.6 + $0.72 = 約 $1.3 / 月。ほかのサービスは無料利用枠を引く前の金額を別に確かめる。
- AI ツールを使った箇所と、自分で確かめた範囲：Claude Code に、コードの読み取り、変更案、Terraform の plan / apply の実行を任せた。plan の差分は自分でも読み、削除や置き換えがないことを確かめてから適用した。パスワードは AI に見せず、自分で Secrets Manager に入力した。
- 気づき・疑問：
  - 安いモデルほど、日本語の質が落ちた（Nova Micro、手元の qwen2.5:1.5b）。料金・速さ・質はトレードオフだとわかった。
  - 「接続先を変える」は、接続・認証・入力・出力・上限・時間の 6 つを合わせる作業で、失敗の手がかり（401 など）から、どこが合っていないかを絞れた。
  - 疑問：クラス全員が使ったときの全体の料金と、Nova Lite がほかのモデルよりなぜ速いのか。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。1 か所だけの変更で、前後を比べやすく、料金も下がる可能性があるため。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` の環境変数 `MODEL_ID`（`us.amazon.nova-lite-v1:0` -> `us.amazon.nova-micro-v1:0`）だけ（update in-place）。`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 変更の前後の結果（同じ質問での違い）：「桃太郎の話を3行で教えて」を、Lambda を直接呼んで 2 回ずつ送った（画面のログインは使っていない）。

| | Nova Lite | Nova Micro |
|---|---|---|
| ログの `Using model` | us.amazon.nova-lite-v1:0 | us.amazon.nova-micro-v1:0 |
| 出力トークン | 72 / 70 | 86 / 95 |
| 実行時間（起動直後 / 起動済み） | 3069 ms / 700 ms | 2766 ms / 801 ms |
| 回答 | 自然な 3 行 | 「無事故無災害に」など、少し不自然な日本語 |

実行時間は 1 回ずつの測定で、差は言えない。Micro のほうが日本語が崩れた。

- 戻し方と、戻した結果：`terraform.tfvars` の `model_id` を Lite に書き直し、plan（`Plan: 0 to add, 1 to change, 0 to destroy.`）と apply をやり直した。そのあとの `terraform plan` は `No changes.`。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：B（手元の PC で動かす LLM）。Ollama ＋ ngrok、モデルは `qwen2.5:1.5b`。（Gemini API も `curl` で最小の 1 リクエストを通して仕様を確かめたが、Lambda には接続していない）
- API の仕様（認証・リクエストとレスポンスの形）：`POST <公開URL>/api/chat`。認証は HTTP Basic（ngrok の入口で確認し、通らないと 401 で PC まで届かない）。リクエストは `{"model", "messages":[{"role","content"}], "stream":false, "options":{...}}`、回答は `message.content`。履歴の形（`user` / `assistant`、`content` は文字列）は画面の履歴と同じで、変換が少なくて済んだ。
- API キーの渡し方：「ユーザー名:パスワード」を、Terraform を通さずに AWS CLI で Secrets Manager に保存した（`read -s` で入力し、画面と履歴に残さない）。`lambda.tf` で、シークレットの読み取り権限（`secretsmanager:GetSecretValue`、そのシークレットだけ）と、ARN を渡す環境変数を足した。Lambda は最初の 1 回だけ読んで、グローバル変数に入れる。公開 URL は書かない。
- 観測した失敗と、その原因・修正の根拠：
  - 1 回目は HTTP 401（認証）。ログは `Ollama HTTP error: 401`。シークレットの読み取りは成功していたので、Lambda は PC の入口まで届いて、鍵を断られたとわかった。入力した「ユーザー名:パスワード」が、ngrok に設定したものと合っていないと考え、`put-secret-value` で入れ直した。
  - Lambda は鍵を最初の 1 回だけ読んで覚えるので、設定を更新して Lambda を起動し直させてから、もう一度送った。
- 動作の結果（Lambda のログなど）：入れ直したあと、`Using model: qwen2.5:1.5b`、`Ollama response: {...}` が出て、200 で返った。実行時間は 11.7 秒（初回。モデルの読み込み）と 3.6 秒。回答は桃太郎として正しくなかった（1.5B の小さなモデルのため）。plan は `Plan: 1 to add, 1 to change, 0 to destroy.`（シークレットの読み取り権限の追加と、Lambda の更新）。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`Plan: 0 to add, 1 to change, 1 to destroy.`（Lambda の環境変数を戻し、読み取り権限を削除）。apply のあとの plan は `No changes.`。ログは `Using model: us.amazon.nova-lite-v1:0` に戻った。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：エラーが 0 件／応答時間（コールドスタートを除く）が Blue の 2 倍以内／ログの `stopReason` が `end_turn`（回答が途中で切れない）。Green が 3 件未満なら、呼び出しを追加する。
- 2-1 Green の変更：`index.py` の `temperature` を 0.7 から 0.2 に変えた（1 か所だけ）。
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（API のデプロイと呼び出し許可の置き換え）
  - カナリア（`stable_version = "1"`、`canary_weight = 0.1`）：`Plan: 0 to add, 2 to change, 0 to destroy.`
  - 切り替え（`stable_version = "2"`、`canary_weight = 0`）：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version "1" -> "2"`、`routing_config` が消える）
  - 切り戻し（`stable_version = "1"`）：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version "2" -> "1"`）
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：30 回で Blue 29・Green 1 だったので、60 回追加した。ログでは、Blue（版 1）87 回、Green（版 2）6 回。エラーは両方 0、`stopReason` はすべて `end_turn`、`temperature` はログのリクエストで 0.7 と 0.2 の違いを確かめた。平均応答時間（コールドスタートを除く）は Blue 557 ms、Green 470 ms。
- 2-1 切り替えたか、切り戻したか、その理由：基準をすべて満たしたので切り替えた（20 回すべて版 2 が答えた）。そのあと、手順 6 として切り戻しも行った（10 回すべて版 1）。
- 2-1 切り戻しにかかった時間：Terraform で 32 秒（plan と apply）。AWS CLI でエイリアスを直接戻したときは 1.5 秒。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：`terraform plan` に `function_version = "1" -> "2"`（`Plan: 0 to add, 1 to change, 0 to destroy.`）が出た。このまま適用すると切り戻しが取り消されるので、実物（版 1）にコードをそろえた（`stable_version = "1"`）。そろえたあとの plan は `No changes.`。緊急の切り戻しは、あとでコードを実物に合わせるところまでが作業だとわかった。
- 2-2 使った AI と、指示（貼り付け）：Claude Code（実行の前に確認を求める設定。`-auto-approve` は使っていない）。指示は、問題文の例を使った。Green の変更は `index.py` の `maxTokens` を 512 から 16 にする（わざと壊した Green）。判断の基準は、エラー 0 件、応答時間が Blue の 2 倍以内、回答が途中で切れない（`stopReason` が `max_tokens` でない）。承認は、デプロイ・カナリアの状況・切り替えの 3 か所。
- 2-2 ① デプロイの報告と、自分の判断：AI は、実行先のアカウントが state と一致すること（ID は書かない）、`Plan: 0 to add, 2 to change, 0 to destroy.`、変わるのは Lambda のコードと `live` の振り分けだけで、削除・置き換えがないことを報告し、止まった。私は「承認」と書いた。なお、AI が適用しようとしたとき `Saved plan is stale` と出た。実物を確かめると、plan はすでに適用されていた（誰が適用したかは確かめていない）。
- 2-2 ② カナリアの状況の報告と、自分の判断：AI は表で報告した。Blue（版 1）122 回、Green（版 3）12 回。エラーはどちらも 0。応答時間（コールドスタートを除く）は Blue 733 ms、Green 450 ms。ただし Green は 12 回すべて `stopReason` が `max_tokens` で、回答が途中で切れていた。AI は、基準に違反するので切り戻しを提案した。エラーの件数だけを見ると「問題なし」に見えるところだった。自分の判断：切り戻す。
- 2-2 ③ 切り替えの報告と、自分の判断：Green は基準に違反したので、切り替えではなく切り戻しにした。AI は、切り戻しの plan（`canary_weight = 0`、`Plan: 0 to add, 1 to change, 0 to destroy.`、`aws_lambda_alias.live` の `routing_config` が消えるだけで、削除・置き換えなし）を報告して止まり、私が「承認」と書いてから、保存した plan を適用した（`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`）。適用後、エイリアス `live` を 20 回呼んで、すべて版 1 が答えたこと、`terraform plan` が `No changes.` になることを確かめた。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：AI が最初に確かめた「実行先のアカウントが `allowed_account_ids` と一致するか」は、`allowed_account_ids` をコメントアウトしたままだったので「未設定」と出た（そのため、state のアカウントとの一致で確かめ直した）。2-1 は、私が決めた基準で一連の作業を流れで行ったが、2-2 は 3 か所で止まるので、判断を自分で行えた。ルールに反した動きは見つからなかった（`terraform destroy` や `-auto-approve` は使っていない）。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：未定。決まったら書き直して push する）
- `terraform destroy` の最後の行：（未実施）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：（未実施）
