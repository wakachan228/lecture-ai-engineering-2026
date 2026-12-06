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
- STEP 4 の `cloudfront_distribution_id`：E1VPB82S4ZHW80
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T14:25:29.059000+00:00 2026/12/06/[$LATEST]4fe232fef24849dab9b6bc7faac2f337 Using model: us.amazon.nova-lite-v1:0
2026-12-06T14:25:31.256000+00:00 2026/12/06/[$LATEST]4fe232fef24849dab9b6bc7faac2f337 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-06T14:25:34.794000+00:00 2026/12/06/[$LATEST]4fe232fef24849dab9b6bc7faac2f337 Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambda（Amazon Web Services Lambda）は、サーバーレスコンピューティングサービスです。AWS Lambdaは、コードを動的に実行し、特定のイベントに応じて自動的に実行、拡張、および縮小する機能を提供します。以下に主な特徴と利点をまとめます。\n\n### 主な特徴\n\n1. **サーバーレスアーキテクチャ**:\n   - サーバーの管理やインフラストラクチャのセットアップ、スケーリングの心配が不要です。\n   - コードの実行にのみ集中できます。\n\n2. **イベント駆動型**:\n   - Lambda関数は、AWSの他のサービス（例：S3バケット、DynamoDBテーブル、API Gatewayなど）のイベントによってトリガーされます。\n   - イベントソースは多岐にわたり、カスタマイズが可能です。\n\n3. **自動スケーリング**:\n   - Lambdaは、トラフィックの増減に応じて自動的にコンピューティングリソースをスケールします。\n   - リソースの使用に応じて課金されるため、コスト効率が高い。\n\n4. **マルチ言語サポート**:\n   - 現在、AWS LambdaはNode.js、Python、Java、C#、Go、Ruby、PowerShell、およびカスタムランタイム（例：PulumiやTerraform）をサポートしています。\n\n5. **短いレスポンス時間**:\n   - Lambda関数は、コールドスタート（初回の遅延）とホットスタート（再利用可能な状態の保持）の両方をサポートしています。\n\n### 利点\n\n1. **コスト効率**:\n   - 使用している分だけ支払う従量課金モデルです。アイドル状態のときは料金がかかりません。\n   - インフラストラクチャの管理や維持コストが削減されます。\n\n2. **スケーラビリティ**:\n   - トラフィックの増加に応じて自動的にスケールします。必要な計算リソースを柔軟に調整できます。\n\n3. **開発の効率化**:\n   - サーバーサイドのインフラストラクチャのセットアップや管理に集中する必要がないため、開発者はコードの作成に集中できます。\n\n4. **高可用性**:\n   - Lambda関"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 7, "outputTokens": 512, "totalTokens": 519, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T14:25:34.797000+00:00 2026/12/06/[$LATEST]4fe232fef24849dab9b6bc7faac2f337 REPORT RequestId: 11aaaed9-cf7c-494a-ae3f-e419984b4b11	Duration: 7628.83 ms	Billed Duration: 8046 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 417.06 ms
```

- 気づき・疑問：TerraformによるAWSリソースの構築から、認証、LLMによる回答生成までの一連の流れを確認できた。また、未認証のAPIアクセスが拒否されることを確認した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformによる初回デプロイ、認証、回答生成、ログ確認、月額費用の試算を行った。
- 基礎の記録：
  - 動作：2026年12月6日23時25分頃（JST）にNova Liteによる回答生成を確認した。入力7トークン、出力512トークン、Lambda実行時間7628.83ms、最大メモリ使用量92MBであった。共有Bedrockへの切り替えもログで確認した。
  - 公開範囲：画面のURLにはアクセスできるが、登録済みユーザーのみログイン可能である。未認証のAPIアクセスは401となる。一般ユーザーによるサインアップは禁止されている。
  - 構成：CloudFrontで画面を配信し、S3に画面ファイルを保存する。Cognitoで利用者を認証し、API Gatewayを経由してLambdaを呼び出す。Bedrockで回答を生成し、CloudWatch Logsに実行記録を保存する。Terraformのstateは別のS3バケットで管理する。
  - 月額試算：利用者100人、1日10回、月20日利用すると仮定し、月20,000回の質問を想定した。入力単価0.06 USD/100万トークン、出力単価0.24 USD/100万トークンとして、20,000×(7×0.06＋512×0.24)÷1,000,000＝2.466 USD/月となる。
  - 試算条件：無料利用枠適用前の推論費用のみとし、その他のAWSサービスの料金は含まない。
  - 料金参考：第7回講義資料95ページ、https://aws.amazon.com/bedrock/pricing/
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを利用して演習手順の整理、エラーの切り分け、費用試算、解答の記入を行った。コマンドの実行、planの確認、ブラウザでの動作確認は自分で行った。
- 気づき・疑問：LLMを利用したアプリケーションでは、モデルの利用制限やトークン数に応じた費用も考慮する必要があると感じた。また、CloudWatch Logsを用いて動作状況や処理時間を確認できることを学んだ。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-xxxxxxxxxxx-us-east-1 を削除しました。
