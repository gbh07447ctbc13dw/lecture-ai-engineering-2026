# 第7回 解答

## 演習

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
- STEP 4 の `cloudfront_distribution_id`：`E4OGAT1L0PH4C`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T05:32:00.964000+00:00 2026/12/14/[$LATEST]73b539ae2d8c4fd79e41df25bd99e18b Using model: us.amazon.nova-lite-v1:0
2026-12-14T05:32:02.343000+00:00 2026/12/14/[$LATEST]73b539ae2d8c4fd79e41df25bd99e18b Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-14T05:32:03.825000+00:00 2026/12/14/[$LATEST]73b539ae2d8c4fd79e41df25bd99e18b Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はオープンソースの言語モデルで、質問に回答し情報を提供するお手伝いをします。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 27, "totalTokens": 36, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T05:32:03.844000+00:00 2026/12/14/[$LATEST]73b539ae2d8c4fd79e41df25bd99e18b REPORT RequestId: 3bb8248a-fcda-4270-8bca-85a1ac9592c7    Duration: 4681.48 ms    Billed Duration: 5020 ms    Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 338.00 ms
```

- 気づき・疑問：
  - 自分のアカウントの Bedrock は、事前確認（STEP 1 の手順 5）で `ThrottlingException`（Too many tokens per day）になり、アプリの Lambda も共有の Bedrock ロールに切り替わった（`Switching` の行）。実行時間 4.7 秒のうち、`Using model` から `Switching` までの約 1.4 秒は、自分のアカウントでの失敗と再試行にかかっていると読める。
  - モデル（Amazon Nova Lite）が自分を「オープンソースの言語モデル」と説明しており、自己紹介の内容は正しくない。回答の中身は、設定やログ（`Using model:`）で確かめる必要がある。
  - plan の最後の行は `terraform plan` の画面の末尾ではなく、保存した計画（day7.tfplan）を `terraform show` で見て確かめた。`terraform state list` は data ソースも含めて 44 行を表示し、作ったリソースは `data.` 以外の 36 個で、apply の数と一致した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習で simplechat を Terraform で自分のアカウント（us-east-1）にデプロイし、ログ・公開範囲・構成を確かめ、推論の月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-14T05:32（UTC）に画面から 1 回質問。ログの `Using model:` は `us.amazon.nova-lite-v1:0`。自分のアカウントの Bedrock は 1 日の枠が 0（ThrottlingException）のため、共有の Bedrock ロールに切り替わって回答した。`usage` は入力 9・出力 27 トークン。`REPORT` は Duration 4681.48 ms（課金 5020 ms）、メモリ 128 MB 中 92 MB 使用、初回起動（Init Duration）338 ms。
  - 公開範囲：画面の URL（CloudFront）は誰でも開けるが、ログインできるのは `allowed_emails` に書いた 1 アドレスだけ。サインアップの画面（Create Account）はなく、管理者（Terraform）が作ったユーザーだけが使える。API はログインしないと 401 を返し（STEP 5 の curl で確認）、Lambda も Bedrock も呼ばれない。画面ファイルの S3 バケットは一般公開を禁止し、CloudFront からだけ読める。
  - 構成（`terraform state list` の 36 リソースを役割ごとに分けた）：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend`（2 ファイル）
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`、`aws_api_gateway_authorizer.cognito`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method` / `integration` / `method_response` / `integration_response`（POST と CORS 用の OPTIONS）、`aws_api_gateway_gateway_response.cors`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`
    - アプリの処理：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - 回答の生成（Bedrock を呼ぶ権限）：`aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel`、`bedrock:InvokeModelWithResponseStream`、`sts:AssumeRole`）
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
  - 月額試算（推論）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月。1 回あたり入力 9・出力 27 トークン（STEP 5 のログ）。Nova Lite の単価は入力 $0.06・出力 $0.24（100 万トークンあたり、Amazon Bedrock の料金ページの Amazon Nova の表。2026-12-14 に確認）。
    - 計算：20,000 ×（9 × 0.06 ＋ 27 × 0.24）÷ 1,000,000 = 20,000 × 0.00000702 = 約 $0.14／月。
    - 会話を続けると前の会話も入力に入るため、1 回あたり入力 500・出力 300 トークンと仮定すると、20,000 ×（500 × 0.06 ＋ 300 × 0.24）÷ 1,000,000 = 約 $2.04／月。トークン数は質問の長さと会話の長さで大きく変わる。
    - 推論以外（無料利用枠を引く前）：Lambda は 20,000 回 × 5.02 秒 × 0.125 GB = 12,550 GB 秒で約 $0.21、API Gateway は約 $0.07。CloudFront・S3・CloudWatch Logs も、この規模では数十セント程度の見込み。
- AI ツールを使った箇所と、自分で確かめた範囲：Claude Code に手順の確認と answer.md の下書きを手伝わせた。コマンドは自分で実行し、plan の最後の行・作成数（36）・権限・401・ログの各行は自分の画面で確かめた。単価は料金ページで自分で確かめた。
- 気づき・疑問：月額の大半はトークン数で決まり、1 回の質問の短いログだけでは過小に見積もる。会話履歴をすべて送る作りなので、会話が長いほど入力トークンが増える。実運用なら、履歴の上限を決めるか、要約して送る工夫が要ると考えた。料金ページには名前の似た Amazon Nova 2 Lite（入力 $0.30〜0.33・出力 $2.50〜2.75）も載っており、取り違えると 5〜10 倍の見積もりになる。`model_id`（us.amazon.nova-lite-v1:0）と料金表の行を突き合わせて確かめた。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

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

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：第8回の提出後、2026-12-14 中）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：