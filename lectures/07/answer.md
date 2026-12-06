# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：+ website_bucket_name        = (known after apply)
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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-049880118dc350af2cb380a400"
- STEP 4 の `cloudfront_distribution_id`：E36M7CGTOFH1CV
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T13:11:01.289000+00:00 2026/12/06/[$LATEST]fa6c3da6cdf64710ae65dda9ed7042a5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:11:03.368000+00:00 2026/12/06/[$LATEST]fa6c3da6cdf64710ae65dda9ed7042a5 Bedrock response: {"output": {"message": {"content": [{"text": "「ここでは」という言葉は、日本語で特定の場所や状況について話す際に使われます。これは「この場所では」や「この状況では」といった意味合いを持っています。例えば：\n\n1. **場所を指示する用法**:\n   - 「ここでは、コーヒーを無料で提供しています。」\n     これは、その特定の場所（例えば、カフェ）でコーヒーが無料であることを示しています。\n\n2. **状況や状況説明の用法**:\n   - 「ここでは、新しい規則が適用されます。」\n     これは、特定の状況や条件下で新しい規則が適用されることを示しています。\n\n以下に、いくつか例文を挙げてみます：\n\n- 「ここでは、全てのスタッフが日本語を話します。」\n- 「ここでは、予約なしでは入れませんのでご了承ください。」\n- 「ここでは、静かにしてください。」\n\nこれらの例文は、特定の場所や状況において何が適用されるか、または何が期待されるかを示す際に使われます。\n\n他にお探しの文脈や、具体的な質問があれば、教えてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 247, "totalTokens": 250, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:11:03.371000+00:00 2026/12/06/[$LATEST]fa6c3da6cdf64710ae65dda9ed7042a5 REPORT RequestId: aef9d4c1-9290-4391-a668-1a558f4c8e8d    Duration: 3598.23 ms    Billed Duration: 3862 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 262.93 ms
2026-12-06T13:11:07.439000+00:00 2026/12/06/[$LATEST]fa6c3da6cdf64710ae65dda9ed7042a5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:11:09.268000+00:00 2026/12/06/[$LATEST]fa6c3da6cdf64710ae65dda9ed7042a5 Bedrock response: {"output": {"message": {"content": [{"text": "「ここでは」という表現は、特定の場所や状況について説明する際に使用されます。例えば、以下のように使われることがあります：\n\n1. **場所に関する説明**:\n   - 「ここでは、禁煙です。」\n     これは、その場所（例えば、レストランやオフィスなど）で喫煙が禁止されていることを示しています。\n\n2. **状況や条件に関する説明**:\n   - 「ここでは、全ての客に割引が適用されます。」\n     これは、その特定の店舗やサービスで割引が適用されることを示しています。\n\n3. **ルールを説明する用法**:\n   - 「ここでは、携帯電話の使用は禁止されています。」\n     これは、その場所（例えば、図書館や教室など）で携帯電話の使用が許可されていないことを示しています。\n\n以下に、いくつか例文を挙げてみます：\n\n- 「ここでは、毎週火曜日が定休日です。」\n- 「ここでは、学生証を見せないと入店できません。」\n- 「ここでは、英語での対応が可能です。」\n\nこれらの例文は、特定の場所や状況において何が適用されるか、または何が期待されるかを示す際に使われます。\n\nさらに詳しい説明や、具体的な状況に応じた例文が必要であれば、詳細な情報をお聞かせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 257, "outputTokens": 299, "totalTokens": 556, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:11:09.290000+00:00 2026/12/06/[$LATEST]fa6c3da6cdf64710ae65dda9ed7042a5 REPORT RequestId: 1ff1e9e7-cb13-4917-acdd-ade3c0b05bf7    Duration: 1850.86 ms    Billed Duration: 1851 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-06T13:11:20.840000+00:00 2026/12/06/[$LATEST]fa6c3da6cdf64710ae65dda9ed7042a5 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:11:23.899000+00:00 2026/12/06/[$LATEST]fa6c3da6cdf64710ae65dda9ed7042a5 Bedrock response: {"output": {"message": {"content": [{"text": "「ここでは何が質問できますか？」という質問は、その場所や状況における質問の範囲や適切な内容について知りたい場合に使われます。例えば、以下のような場合に使われる可能性があります：\n\n1. **イベントや会議での質問時間**:\n   - 「ここでは何が質問できますか？」\n     これは、講演会や会議の最後で、参加者に何を質問できるか尋ねる場合です。\n\n2. **サポートやヘルプデスク**:\n   - 「ここでは何が質問できますか？」\n     これは、サポートセンターやヘルプデスクに電話をかけた際に、どのような質問に対応してもらえるか尋ねる場合です。\n\n3. **ウェブサイトやフォーラム**:\n   - 「ここでは何が質問できますか？」\n     これは、ウェブサイトのFAQページやフォーラムの利用規則を尋ねる場合です。\n\nこれらの例では、質問の範囲や内容、どのような質問が許容されるかを知りたい場合に使われます。\n\n具体的な場所や状況に応じて、以下のような回答が考えられます：\n\n- **イベントや会議**:\n  - 「ここでは、講演内容に関連する質問であれば何でも結構です。ただし、個人的な質問は控えてください。」\n\n- **サポートセンター**:\n  - 「ここでは、製品の使用方法やトラブルシューティングに関する質問に対応します。ただし、購入に関する質問は別の窓口をご利用ください。」\n\n- **ウェブサイトやフォーラム**:\n  - 「ここでは、製品の使用方法や機能に関する質問に回答します。ただし、個人情報や機密情報に関する質問は回答できません。」\n\nそれぞれの場所や状況に応じた適切な質問の範囲や内容を確認することが重要です。具体的な場所や状況が分かれば、より詳細な回答を提供できます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 567, "outputTokens": 393, "totalTokens": 960, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:11:23.910000+00:00 2026/12/06/[$LATEST]fa6c3da6cdf64710ae65dda9ed7042a5 REPORT RequestId: 114042d6-7172-4383-8b1c-d2ae294e3d1e    Duration: 3070.01 ms    Billed Duration: 3071 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：AWSの使い方に慣れるのに時間がかかりそう

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装
- やったこと：演習の初回デプロイと動作確認を完了し、ログと Terraform の構成を確認して、月額推論料金を試算した。続けて Nova Micro に変更し、plan・apply・同じ質問での比較を行い、Nova Lite に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **動作**
  - 確認時刻：2026-12-06 13:11 UTC 前後
  - モデル：`us.amazon.nova-lite-v1:0`
  - ログで確認した 3 回の利用量：1 回目 3 入力 / 247 出力トークン、2 回目 257 入力 / 299 出力トークン、3 回目 567 入力 / 393 出力トークン
  - 3 回の平均：約 276 入力 / 313 出力トークン
  - Lambda 実行時間：2 回目 1850.86 ms、3 回目 3070.01 ms（ログに表示された 1 回目はコールドスタートを含む 3598.23 ms）
  - 未認証のチャット API は `HTTP/2 401` を返し、認証済みの画面では回答を確認した。

  **公開範囲**
  - 画面：CloudFront で配信し、閲覧できる画面を利用者向けに公開している。ログインできるのは Cognito に登録した、`allowed_emails` のアドレスだけ。
  - API：API Gateway の `/chat` は Cognito の認証トークンを必要とし、ログインせずに呼ぶと 401 になる。
  - サインアップ：画面からのアカウント作成はできず、Terraform で許可されたアドレスだけが登録される。
  - S3 の画面ファイルは CloudFront から配信され、一般公開されない構成。

  **構成**
  - CloudFront：`aws_cloudfront_distribution.website` が画面を配信し、S3 をオリジンとして利用。
  - S3：`aws_s3_bucket.website` と画面用オブジェクトが画面ファイルを保存。
  - Cognito：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、許可された利用者の `aws_cognito_user.allowed` が認証を担当。
  - API Gateway：`aws_api_gateway_rest_api.chatbot`、`/chat` のメソッドと統合が API の入口。
  - Lambda：`aws_lambda_function.chat` がリクエストを処理し、Bedrock を呼ぶ。
  - CloudWatch Logs：`/aws/lambda/simplechat-chat` に Lambda のログを保存。
  - IAM：Lambda の実行ロールと Bedrock 呼び出し用ポリシーを付与。

  **月額試算**
  - 仮定：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
  - 観測したトークン数：会話履歴も含めると入力トークンが増えるため、ログの 3 回の平均として 276 入力トークン、313 出力トークンを使用。
  - モデル単価（公式料金ページ、米国リージョン）：Amazon Nova Lite は入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークン。
  - 推論の月額：`20,000 × (276 × $0.06 / 1,000,000 + 313 × $0.24 / 1,000,000) = 約 $1.83/月`
  - 内訳：入力トークン分 約 $0.33/月、出力トークン分 約 $1.50/月。これは無料利用枠を適用する前の推論料金のみ。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs の料金は利用量に応じて別途かかる。
- AI ツールを使った箇所と、自分で確かめた範囲：AI は回答ファイルの基礎・実装欄への記録作業を補助した。実行先の認証、Terraform の差分と apply、Lite/Micro の環境変数、ログ、公式料金ページの単価と計算式は自分で確認した。
- 気づき・疑問：会話履歴があると入力トークン数が増えるため、月額試算では最初の1回だけでなく、複数回の平均を使う方が妥当だった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：model_idを"us.amazon.nova-micro-v1:0"に変更。モデル変更が質問への挙動に一番効きそうに思ったため。
- plan の差分（最後の行と、変わるリソース）：

```text
  # aws_lambda_function.chat will be updated in-place
  ~ environment {
      ~ variables = {
          ~ "MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
        }
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

変わるリソースは `aws_lambda_function.chat` 1 件だけで、環境変数 `MODEL_ID` が更新される。削除（destroy）や置換（replace）はない。

- 変更の前後の結果（同じ質問での違い）：同じ質問「ここでは何が質問できますか？」を使った。Lite は通常の箇条書きで回答し、入力 8 / 出力 287 トークン、実行時間 3581.02 msだった。Micro は同じ質問に対してより詳細な7分類の回答を返し、入力 8 / 出力 339 トークン、実行時間 3575.00 ms（コールドスタート 362.48 msを含む）だった。両方とも Lambda は HTTP 200 相当で成功し、ログでは Lite と Micro のモデル名がそれぞれ確認できた。
- 戻し方と、戻した結果：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻し、`terraform plan -out=day7.tfplan` で `MODEL_ID` の 1 件更新だけを確認した。保存した plan を適用し、`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`となった。同じ質問を再実行したところ Lite に戻り、Lambda の環境変数とログも Lite を示した。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケットXXXを削除しました。
