# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3U162HM01XLTL`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T08:23:41.783000+00:00 2026/12/05/[$LATEST]c807b015b97d4e74b891c0a299e352b2 Using model: us.amazon.nova-lite-v1:0
2026-12-05T08:23:42.486000+00:00 2026/12/05/[$LATEST]c807b015b97d4e74b891c0a299e352b2 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？何か質問や話したいことがありますか？"}], "role": "assistant"}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 24, "totalTokens": 30, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T08:23:42.502000+00:00 2026/12/05/[$LATEST]c807b015b97d4e74b891c0a299e352b2 REPORT RequestId: 87d35b2b-e484-45cb-b86d-53e8112918c9 Duration: 2410.15 ms Billed Duration: 2732 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 321.17 ms
```

- 気づき・疑問：
  - plan で「作成 36 件のみ、削除 0 件」と確かめてから apply したので、保存した計画（day7.tfplan）に書かれた内容だけが適用された。
  - Lambda の権限は、`bedrock:InvokeModel` と `bedrock:InvokeModelWithResponseStream` が `Resource = "*"` で許可されていた。どのモデルでも呼べる広さなので、実運用なら対象を絞る余地がある。
  - ログインなしの API 呼び出しは API Gateway が 401（`UnauthorizedException`）で止めていて、Lambda は呼ばれなかった。
  - 自分のアカウントの Bedrock を直接呼べた（STEP 1 のテストで確認）。共有の Bedrock への切り替えは使わなかった。
  - つまずき：plan を保存するコマンドの末尾に余分な `]` を付けてしまい、保存名が `day7.tfplan]` になって、grep の結果が一部しか表示されなかった。名前を直して作り直し、4 種類のリソースが `will be created` になっていることを確かめ直した。
  - 疑問：401 の応答に `access-control-allow-origin: *` が付いていた。認証があれば、`*` のままでも問題ないのか。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1まで（発展2は未実施）
- やったこと：演習の STEP 1〜5 を実施した。自分用の AWS アカウントにログインし、Terraform で simplechat を初回デプロイして、公開 URL でのログイン・回答・ログ・認証を確かめた。あわせて、構成の整理と月額の試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：ログイン後に質問すると回答が返った。Lambda のログで、時刻 2026-12-05 08:23 UTC（日本時間 17:23）、使ったモデル `us.amazon.nova-lite-v1:0`、トークン数（入力 6・出力 24・合計 30）、実行時間（Duration 2,410 ms、Billed 2,732 ms、メモリ 90 MB / 128 MB）を確かめた。Init Duration（321 ms）があり、最初の呼び出し（コールドスタート）だった。
  - 公開範囲：画面は CloudFront の公開 URL から誰でも開けるが、チャットはログインが必要。API は Cognito の認証（API Gateway の authorizer）を通り、ログインなしの呼び出しは 401。サインアップはできず、ログインできるのは `allowed_emails` に書いた 1 人だけ。S3 は `public_access_block` で公開を禁止し、画面は CloudFront 経由で配信される。
  - 構成（`terraform state list` で確認、36 件）：
    - 画面の配信：CloudFront（`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`）
    - 画面ファイルの保存：S3（`aws_s3_bucket.website`、`aws_s3_object.*`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`）
    - 利用者の認証：Cognito（`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`）
    - API の入口：API Gateway（`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_stage.prod` など）
    - アプリの処理：Lambda（`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`）
    - 回答の生成：Bedrock。専用のリソースはなく、`aws_iam_role_policy.chat_lambda_bedrock` の権限と、Lambda の環境変数 `MODEL_ID` で呼び出す。
    - ログ：CloudWatch Logs（`aws_cloudwatch_log_group.chat_lambda`）
  - 月額試算（推論のみ。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs は含まない。無料利用枠は引く前）：
    - 単価：Amazon Nova Lite、米国内・Standard で入力 $0.06、出力 $0.24（100 万トークンあたり。確認日：　　　　）
    - 前提 A（今回のログの実測）：1 回あたり入力 6・出力 24 トークン、月 20,000 回 → 20,000 ×（6×0.06 ＋ 24×0.24）÷ 100 万 ＝ 約 $0.12／月。実測は短いあいさつの 1 回だけなので、実際の利用より小さい。
    - 前提 B（講義資料の仮定）：1 回あたり入力 2,000・出力 500 トークン、月 20,000 回 → 入力 40M × 0.06 ＋ 出力 10M × 0.24 ＝ $4.80／月
- AI ツールを使った箇所と、自分で確かめた範囲：手順の読み方の確認、コマンドの入力ミスの切り分け、記録の文面の下書きに、AI（Claude）の支援を受けた。AWS へのログイン、plan・apply・curl・ログのコマンドの実行、画面での動作確認、plan とログの読み取りは、自分で行った。実装・発展1では、変更する箇所の案内と、`index.py`・`lambda.tf` のコード案の作成に、AI（Claude）の支援を受けた。変更の適用（plan の確認と apply）、画面とログでの動作確認、元に戻す作業、片付けは、自分で実行して確かめた。
- 気づき・疑問：（演習の欄と同じ内容でよければ、同じ文面を書く。または、感想を自分の言葉で書き換える）
- 気づき・疑問：
  - plan を先に読み、削除（destroy）が意図したものだけかを確かめてから apply する流れが、安全に変更するために大事だと分かった。
  - 同じ nova-lite でも、回答の文面と出力トークンが毎回変わるので、1 回の測定では、モデルの違いを断定できないと分かった。
  - Gemini の API キーを Secrets Manager で渡すと、キーが state やコードに残らず、権限もそのシークレットだけに絞れる。
  - 無効なキーでは 401 が返り、「認証」を疑うという切り分けが役に立った。
### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：
- 変更したところと理由：`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更した。もっとも小さい変更で、plan の差分を読む練習ができ、モデルの違いを同じ質問で比べられるため。
- plan の差分（最後の行と、変わるリソース）：Lambda の環境変数 `MODEL_ID` の1件だけが更新された（`Plan: 0 to add, 1 to change, 0 to destroy.`）。作り直しや削除はなく、apply は 7 秒で完了した。

```text
（ここに、コピーした差分を貼る）
```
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


- 変更の前後の結果（同じ質問での違い）：質問は「桃太郎の話を3行で教えてください」。

  | 項目 | 変更前（nova-lite） | 変更後（nova-micro） | 戻した後（nova-lite） |
  |---|---|---|---|
  | 入力トークン | 45 | 153 | 11 |
  | 出力トークン | 93 | 84 | 69 |
  | Duration | 2879.79 ms | 2653.85 ms | 2746.66 ms |
  | 回答の印象 | 生まれから鬼退治、宝の持ち帰りまで丁寧 | 短く簡潔。「産まれた勇者」がやや不自然 | 簡潔で自然。内容は変更前と少し違う |

  - 入力トークンの差は、会話履歴が一緒に送られたためで、モデルの差ではない。変更前と変更後は履歴あり、戻した後は「会話をクリア」してから測った。
  - 同じ nova-lite でも、回答の文面と出力トークンが毎回変わった。1回の測定では、モデル間の速さの差は断定できない（傾向としては nova-micro がやや速かった）。
- 戻し方と、戻した結果：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に書き戻し、`terraform plan -out=day7.tfplan` で差分が `nova-micro → nova-lite` の1件だけであることを確認してから、`terraform apply day7.tfplan` を実行した。ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻ったことを確認した。
### 発展1 の記録

- 接続先と、使ったモデル：外部の LLM API の Gemini API（`generativelanguage.googleapis.com`、`gemini-3.5-flash-lite`）。`terraform.tfvars` の `model_id` を書き換え、Lambda の環境変数 `MODEL_ID` で渡した。
- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証は、ヘッダー `x-goog-api-key`（Bedrock は Lambda の実行ロール）。
  - 履歴は `contents`（役割は `user`・`model`）、本文は `parts[].text`、生成の設定は `generationConfig`。Bedrock の `assistant` は、送るときだけ `model` に変えた。
  - 回答は `candidates[0].content.parts[].text`、トークン数は `usageMetadata`。考えている途中の `thought` は除いて連結した。
  - HTTP の呼び出しは、標準ライブラリの `urllib.request`（待ち時間は 25 秒。API Gateway の上限 29 秒より短くした）。
- API キーの渡し方：AWS CLI で Secrets Manager に保存した（`aws secretsmanager create-secret`）。Terraform は、`data "aws_secretsmanager_secret"` で ARN だけを読み、キーの値は state に入れていない。Lambda の実行ロールには、このシークレットだけを対象にした `secretsmanager:GetSecretValue` を付けた。Lambda は `get_secret_value` でキーを読み、グローバル変数に入れて使い回す。キーはコードにも Git にも書いていない。
- 観測した失敗と、その原因・修正の根拠：
  - 最初の `curl` が 401（`API key not valid`、`UNAUTHENTICATED`、`ACCESS_TOKEN_TYPE_UNSUPPORTED`）。認証の失敗で、Codespaces に設定されていたキーが、使えない状態だった。Google AI Studio でキーを作り直し、ターミナルに設定し直したところ、同じ `curl` が成功した。
  - 手順書の表のとおり、401・403 は「認証」を疑う、という切り分けが役に立った。
- 動作の結果（Lambda のログなど）：画面から「桃太郎の話を3行で教えてください」を送り、回答が返った。ログは次のとおり。
  - `Using model: gemini-3.5-flash-lite`
  - `Gemini usage`：入力 10・出力 37・合計 47 トークン、`finishReason: STOP`
  - `REPORT`：Duration 3565.15 ms、Billed Duration 3958 ms、Init Duration 392.32 ms（最初の呼び出し）
  - 比較（Bedrock の nova-lite は、入力 11・出力 69、Duration 2746.66 ms）：Gemini は回答が短く、外部の API を呼ぶ分、少し時間がかかった。1回の測定なので、傾向として記録する。
- plan（アカウント ID・メールは伏せ字）：

```text
 # aws_iam_role_policy.chat_lambda_gemini_secret will be created
  # aws_lambda_function.chat will be updated in-place
Plan: 1 to add, 1 to change, 0 to destroy.

```

  Secrets Manager の読み取り権限を 1 件追加し、Lambda を 1 件更新した。削除はなかった。
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：（元に戻したあとに書く）
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：`index.py` と `lambda.tf` は `git restore` で戻し、`terraform.tfvars` の `model_id` は `us.nova-lite-v1:0` ではなく、元の `us.amazon.nova-lite-v1:0` に書き直した。plan の最後の行は `Plan: 0 to add, 1 to change, 1 to destroy.`（Secrets Manager の読み取り権限 1 件が外れ、Lambda が 1 件更新された）。`terraform apply` は `Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`。画面から質問して回答が返り、ログの `Using model:` が `us.amazon.nova-lite-v1:0` に戻ったことを確認した（入力 11・出力 49・合計 60 トークン、Duration 2811.07 ms）。Secrets Manager のシークレット（`simplechat/gemini-api-key`）は残してあり、片付けのときに削除する。

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：`terraform plan -destroy -out=...` で 36 件の削除を確かめてから、`terraform apply` で実行した。最後の行は `Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
- Gemini の API キーのシークレット：`aws secretsmanager delete-secret ... --force-delete-without-recovery` で削除し、`list-secrets` で何も残っていないことを確かめた。

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
