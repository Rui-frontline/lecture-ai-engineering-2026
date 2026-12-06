# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：terraform apply "day7.tfplan"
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`："EDFQKIAOTUHD8"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T07:36:53.024000+00:00 2026/12/06/[$LATEST]4c613b020dc3453a955e3f847159e841 Using model: us.amazon.nova-lite-v1:0
2026-12-06T07:36:53.806000+00:00 2026/12/06/[$LATEST]4c613b020dc3453a955e3f847159e841 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はプログラムなので感情や調子はありませんが、今日あなたがどのようにお過ごしでしょうか？何かお手伝いできることはありますか？😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 8, "outputTokens": 36, "totalTokens": 44, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T07:36:53.824000+00:00 2026/12/06/[$LATEST]4c613b020dc3453a955e3f847159e841 REPORT RequestId: edb325f3-e6a3-4188-a64d-414cfef8e5aa  Duration: 2437.12 ms    Billed Duration: 2752 ms        Memory Size: 128 MB   Max Memory Used: 90 MB  Init Duration: 314.65 ms
2026-12-06T07:37:32.192000+00:00 2026/12/06/[$LATEST]4c613b020dc3453a955e3f847159e841 Using model: us.amazon.nova-lite-v1:0
2026-12-06T07:37:34.749000+00:00 2026/12/06/[$LATEST]4c613b020dc3453a955e3f847159e841 Bedrock response: {"output": {"message": {"content": [{"text": "雨の日に家でゆっくりリラックスするのに最適な活動がたくさんありますよ！以下にいくつかのアイデアを挙げますね：\n\n1. **読書**：好きな本や小説を読むことで、頭の中を落ち着かせることができます。\n\n2. **映画やドラマ鑑賞**：好きな映画やシリーズを観るのも、雨の日にぴったりのリラックス法です。\n\n3. **音楽を聴く**：好きな曲や音楽を聴きながら、くつろぐのもおすすめです。\n\n4. **お風呂**：温かいお風呂に浸かってリラックスすることも、心身を癒す良い方法です。\n\n5. **料理やお菓子作り**：好きな料理やお菓子を作ることで、創造性を発揮し、楽しい時間を過ごせます。\n\n6. **ヨガやストレッチ**：体の緊張をほぐし、心を落ち着かせる効果があります。\n\n7. **手芸やクラフト**：手芸やクラフトに時間を費やすことで、集中力が養われ、ストレス解消にもつながります。\n\n8. **ゲーム**：ビデオゲームやボードゲームで楽しい時間を過ごすのも一つの方法です。\n\n9. **瞑想**：深呼吸や瞑想で心を落ち着かせることも、リラックスするのに効果的です。\n\n10. **散歩**：雨の日の散歩は、外の空気を感じながら、心をリフレッシュできます。\n\n雨の日に、あなたにぴったりのリラックス方法を見つけて、心地よい時間を過ごしてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 65, "outputTokens": 362, "totalTokens": 427, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T07:37:34.764000+00:00 2026/12/06/[$LATEST]4c613b020dc3453a955e3f847159e841 REPORT RequestId: 29897c41-bfaa-4d8a-817a-c4dde847da1c  Duration: 2572.18 ms    Billed Duration: 2573 ms        Memory Size: 128 MB   Max Memory Used: 90 MB
```

- 気づき・疑問：AWSよりGCPとかのほうが安いのかな？

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：AWSでbedrockチャットをデプロイした
- 基礎の記録（動作・公開範囲・構成・月額試算）：
  - 動作：良好
  - 公開範囲：URLを知っている人
  - 構成：
    - チャット入力の流れは、
    ```
    ブラウザ→API Gateway→Lambda→Bedrock→Lambda→ブラウザ
    ```
    - 画面の配信は、
    ```
    ブラウザ←CloudFront←S3
    ```
  - 月額試算：質問数が月20,000回でおよそ7ドル
- AI ツールを使った箇所と、自分で確かめた範囲：自分でbedrockチャットが正常に動くことを確認
- 気づき・疑問：自分だけが楽しむなら、やはりデプロイせずにローカルで楽しんだほうが費用も安くすみ、セキュリティ的にも安全

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 
- `terraform destroy` の最後の行：Releasing state lock. This may take a few moments...
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：パケット simplechat-tfstate-…-us-east-1 を削除しました。
