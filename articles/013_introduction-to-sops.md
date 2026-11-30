---
title: "SOPS を布教したい"
emoji: "🖋"
type: "tech"
published: true
published_at: 2026-11-30 01:58
---

:::message
この記事は AI の多大なサポートを受けながら書いています。
普段は一切文章を書くことはなくなりましたが、久しぶりに気合を入れて基本は自力で書いています。
:::

## はじめに

SOPS とは `Secret OPerationS` の略で、あらゆるシークレットを暗号化し、Git 管理できるようにするツールです。
SOPS を使うと次のようなメリットがあります。

- Git 管理できるためどんなシークレットがあるか一目瞭然。ローカル `.env` の管理や環境ごとの設定漏れから解放される
    - Git での差分レビューも可能
- ベンダーロックインなし。普段は sops コマンドを使用してエディタで編集するだけで完結する
    - 各クラウド KMS の利用も可能
- **AI エージェントにリポジトリまるごと渡せるようになる！**

日々の開発・運用が本当に楽になるので、布教したく記事を書いてみました。

## SOPS の使い方

実際の運用イメージをつけるため、筆者が推奨する age を利用した運用フローを解説します。

:::details age とは
シンプルさと安全性を重視して設計されたモダンなファイル暗号化ツールおよび暗号化ファイルフォーマットです。
従来の暗号化ツールである PGP（Pretty Good Privacy） を意識し「Actually Good Encryption」の頭文字として命名されています。
:::

0. SOPS, age をインストール

    公式の手順 ([SOPS](https://github.com/getsops/sops/releases), [age](https://github.com/FiloSottile/age#installation)) に従ってください。brew でもインストールできます
    ```bash
    brew install sops age
    ```

1. age 鍵ペアの作成

    各開発メンバーの PC で鍵ペアを作成してください。CI/CD 環境や本番環境用の鍵も作成しておくとよいでしょう

    ```bash
    mkdir -p ~/.config/sops/age
    age-keygen -o ~/.config/sops/age/keys.txt
    # Public key: age1xxx... を控える
    ```

    :::details Mac では
    SOPS が既定で読みに行く場所が `~/Library/Application Support/sops/age/keys.txt` なので、`~/.zshrc` などで鍵ファイルの場所を指定しておきます (Linux では不要です)。

    ```bash
    export SOPS_AGE_KEY_FILE=~/.config/sops/age/keys.txt
    ```
    :::

    :::details すでに何かで使用している SSH 鍵がある場合にはそれを利用しても OK です (流出時の共倒れリスクは考慮に入れてください)。

    ssh-to-age を利用します。利用できるのは ed25519 の鍵のみです。

    ```bash
    brew install ssh-to-age

    # 公開鍵の変換
    ssh-to-age < ~/.ssh/id_ed25519.pub
    # -> age1xxx...

    # 秘密鍵の変換
    mkdir -p ~/.config/sops/age
    ssh-to-age -private-key -i ~/.ssh/id_ed25519 > ~/.config/sops/age/keys.txt
    chmod 600 ~/.config/sops/age/keys.txt
    ```
    :::

2. リポジトリ直下に `.sops.yaml` ファイルを配置

    どのシークレットをどの鍵で開けるようにするかを決めるための設定ファイルです。

    ```yaml
    # .sops.yaml
    keys:
        - &member_1 age1xxx...  # 先ほど控えた値と所有者を分かりやすく記載しておく。
        - &member_2 age1yyy...
        - &cicd     age1zzz...

    creation_rules:
        - path_regex: \.enc\.yaml$
          key_groups:
            - age:
                - *member_1
                - *cicd
                # 対象のシークレットファイルを復号できる鍵を指定する (※厳密な説明ではないが、イメージ)
                # この場合、member_2 は *.enc.yaml を復号できない
    ```

3. `sops` コマンドでシークレットファイルを作成

    ```bash
    sops secret.enc.yaml
    ```

    エディタが開いたら、YAML 形式でシークレットを入力します。

    ```yaml
    db_user: xxx
    db_password: yyy
    ```

    保存しエディタを閉じると、以下のようになります。

    ```yaml
    db_user: ENC[AES256_GCM,data:IckK,iv:svTFP+6tJesMkb/rYcdB5M3bz0jFdwHhIIaGc7fYY6o=,tag:6t/A2rdCGR9e0fTit5lN5g==,type:str]
    db_password: ENC[AES256_GCM,data:Z9Jm,iv:9Pyfocmi3iNuWvKe8Lxbw9onyEcSDcbLoSFOhfhWEYY=,tag:i/7aqCSvdmApwCgUIB0OYA==,type:str]
    sops:
        age:
            - enc: |
                -----BEGIN AGE ENCRYPTED FILE-----
                YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IFgyNTUxOSBqQnZWWm1UeFhXaHEvMjFn
                RFRFVkd4N2dNRE8zQmJrSXNtQW9reUhMRlZBCk4xODZCL002VWplNlBIZmw0YjQy
                STM1am5CZU1VclFUYStKcDF0dit3azQKLS0tIHhyeVVnNzgyTk1VK054K1hIWm5t
                eG9mb3pSY2F0VWpqc2VsNjdkMzhkZWMK1ufUz6DlgiTLMSXUQzRsnCKQV3IvXKBD
                MEuuSXCJPjMSZTye8hXRxg02p13MBQKm4+f9aqf2T/82b+IiEfjlYw==
                -----END AGE ENCRYPTED FILE-----
              recipient: age1mnhhah4fxrjwgc7pgp8yye2ledx86xdc8dq5s5kmtvfkhyl36pfsgntrp6
            - enc: |
                -----BEGIN AGE ENCRYPTED FILE-----
                YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IFgyNTUxOSBFTWUwS09EdUwxUFNnQXZ3
                anNWemN6ODJCOEM3bUhJTjZYVkhSZCt0dG1ZCkpjZEJleVk0RDlOSjZpcFRkaHRp
                ZlRyMkxKWmtsUzB0Z2V1c2hmN3BTT0UKLS0tIERSOU9TZnNTUlFCTmoxM0NJQTFy
                SC9NeGJ6TnljMG1CbnBsTk40aHZUYm8K65bS2iDTR7I1sTUuRUYTiSIm4LqBJ2Of
                kaZIxfAM13o3tWRMapcWRwwv27jzsTlU4z96IKFa2Uh32lgu+Q94Ww==
                -----END AGE ENCRYPTED FILE-----
              recipient: age12fdlhhdeeskp0n94xcqxmrawc3wqx8a2fw83ah0qt2cnhp52zc8qtzq8aq
        lastmodified: "2026-11-29T14:42:43Z"
        mac: ENC[AES256_GCM,data:FsNrbigm59L51gcwrgzQx5teQObnuLXVsad0tH8cVh6xKb6r4PBIh1w9QlMZTP4ua993/Xc3waSblVwyIL8DyK0zFFsJKyAVXxSpgRFJda6weveDTZOuzd+gxDBDPtD5Xi2mr6pEm55/c9ESJsrHSBUjdYrjzQVSDyWNPdCUgyE=,iv:2PFGN2dp2lDF/jctmijsscue9S6kWQ7obVrydHukVhc=,tag:PEUbGtNBoZPxckq2OmN1xg==,type:str]
        unencrypted_suffix: _unencrypted
        version: 3.13.3
    ```

    `.sops.yaml` も `secret.enc.yaml` もコミットします。

4. 復号してシークレットを使用する

    秘密鍵 `~/.config/sops/age/keys.txt` を使用して、`sops -d` で中身を確認できます。
    CI/CD 環境や本番環境では `SOPS_AGE_KEY` に秘密鍵を入れておくことで復号が可能になります。

    ```bash
    sops -d secret.enc.yaml
    # db_user: xxx
    # db_password: yyy
    ```

    `sops exec-env` を使うと、復号した値を環境変数としてコマンドに渡せます。平文をディスクに残さないのがポイントです。

    ```bash
    sops exec-env secret.enc.yaml 'echo "user=$db_user pass=$db_password"'
    # user=xxx pass=yyy
    ```

    一方、`.sops.yaml` で指定していない member_2 の鍵では復号できません。

    ```bash
    sops -d secret.enc.yaml
    # Failed to get the data key required to decrypt the SOPS file.
    #
    # Group 0: FAILED
    #   age1mnhhah4fxrjwgc7pgp8yye2ledx86xdc8dq5s5kmtvfkhyl36pfsgntrp6: FAILED
    #     - | failed to create reader for decrypting sops data key with
    #       | age: identity did not match any of the recipients: ...
    #   age12fdlhhdeeskp0n94xcqxmrawc3wqx8a2fw83ah0qt2cnhp52zc8qtzq8aq: FAILED
    #     - | ...
    #
    # Recovery failed because no master key was able to decrypt the file. ...
    ```

5. メンバーを追加する

    member_2 も復号できるようにするには、`.sops.yaml` に member_2 を追記します。

    ```yaml
    creation_rules:
        - path_regex: \.enc\.yaml$
          key_groups:
            - age:
                - *member_1
                - *member_2  # 追加
                - *cicd
    ```

    `.sops.yaml` を書き換えただけでは既存のファイルには反映されないため、すでに復号できるメンバーが `sops updatekeys` を実行します。

    ```bash
    sops updatekeys secret.enc.yaml
    ```

    これで member_2 も復号できるようになります。シークレットの値は変わらず、`sops.age` に member_2 用の `enc` が1つ増えるだけです。

## SOPS の仕組み

ここまで来て、筆者には以下の疑問がありました。

- なぜ一つの暗号化された値を複数の秘密鍵で復号できるのか
- 復号できる鍵を追加するときに、なぜ暗号化された値を変えずに済むのか

この問いに答えるために、処理フローを書き下してみました。

### 暗号化時の処理フロー

1. シークレットを暗号化するための DEK を作成する

    YAML ファイル1つに対して1つの共通鍵 DEK `Data Encryption Key` をメモリ上に生成します。

2. DEK を使用して各シークレットを暗号化し、置き換える

    ```
    db_user: xxx
    +
    生成した DEK
    ↓
    db_user: ENC[AES256_GCM,data:IckK,iv:svTFP+6tJesMkb/rYcdB5M3bz0jFdwHhIIaGc7fYY6o=,tag:6t/A2rdCGR9e0fTit5lN5g==,type:str]
    ```

3. 公開鍵ごとに DEK を暗号化[^dek-encryption] し、メタデータとして追加

    `.sops.yaml` で指定した公開鍵ごとに `DEK` を暗号化し、メタデータとしてファイルに記録します。

    ```
    DEK
    +
    age1mnhhah4fxrjwgc7pgp8yye2ledx86xdc8dq5s5kmtvfkhyl36pfsgntrp6  # member_1 の公開鍵
    ↓
    sops:
        age:
            - enc: |
                -----BEGIN AGE ENCRYPTED FILE-----
                YWdlLWVuY3J5cHRpb24ub3JnL3YxCi0+IFgyNTUxOSBqQnZWWm1UeFhXaHEvMjFn
                RFRFVkd4N2dNRE8zQmJrSXNtQW9reUhMRlZBCk4xODZCL002VWplNlBIZmw0YjQy
                STM1am5CZU1VclFUYStKcDF0dit3azQKLS0tIHhyeVVnNzgyTk1VK054K1hIWm5t
                eG9mb3pSY2F0VWpqc2VsNjdkMzhkZWMK1ufUz6DlgiTLMSXUQzRsnCKQV3IvXKBD
                MEuuSXCJPjMSZTye8hXRxg02p13MBQKm4+f9aqf2T/82b+IiEfjlYw==
                -----END AGE ENCRYPTED FILE-----
              recipient: age1mnhhah4fxrjwgc7pgp8yye2ledx86xdc8dq5s5kmtvfkhyl36pfsgntrp6
    ```

    cicd の公開鍵でも同様に暗号化し、2つ目の `enc` として追加します。

### 復号時の処理フロー

1. 秘密鍵を読み込む

    `SOPS_AGE_KEY_FILE` で指定したファイルや `~/.config/sops/age/keys.txt`、`SOPS_AGE_KEY` を読み取ります。

2. 自分の秘密鍵で復号できる `sops.age[].enc` を探し、DEK を取り出す

3. 取り出した DEK を使用してシークレットの値を復号する

4. 改ざんがないかを検証する ※詳細は省きます

### 問いの答え

2つの疑問に戻ります。

> - なぜ一つの暗号化された値を複数の秘密鍵で復号できるのか
> - 復号できる鍵を追加するときに、なぜ暗号化された値を変えずに済むのか

答えは「実際のデータを暗号化する鍵 (Data Encryption Key) 」と「その鍵自体を暗号化して守る鍵 (Key Encryption Key)」を分ける二段構えの暗号化方式「エンベロープ暗号化 `Envelope Encryption`」を使用しているからです。

- なぜ一つの暗号化された値を複数の秘密鍵で復号できるのか

    → シークレットを直接公開鍵で暗号化しているわけではなく、共通鍵を使って暗号化し、その共通鍵を各メンバーの公開鍵でそれぞれ暗号化して持っているから

- 復号できる鍵を追加するときに、なぜ暗号化された値を変えずに済むのか

    → すでに復号できる人の秘密鍵で共通鍵を復号し、新しい公開鍵で暗号化した値をメタデータに足しているから

公開鍵暗号は処理が重く大きなデータには向かないため、データ本体は高速な共通鍵で暗号化し、公開鍵では小さな共通鍵だけを暗号化する仕組みとなっています。

## SOPS のメリット・リスク

SOPS への理解が深まったところで、先ほど挙げなかったものも含め、メリットを列挙します。

- (既出) シークレットを Git 管理できる。AI にリポジトリをそのまま渡せるようになる
- (既出) ベンダーロックインなし
- YAML 以外に JSON・.env・INI・バイナリも扱える
- age 鍵の入れ替えがしやすい (共通鍵を包み直すだけで済む)

一方で以下のようなリスクも認識した上で利用することが必要です。

- 秘密鍵が漏れると複数のシークレットが復号可能になる
    - Git をプライベートリポジトリにする、鍵の権限管理により影響範囲が小さくなるようにする、など多重防御が必要
    - 秘密鍵ファイルをコミットしたら元も子もない
- メンバーが抜けた時にはシークレットそのもののローテーションが必要
    - 暗号化をし直しても Git の古いデータはその人の鍵で復号が可能

## 最後に

SOPS は Mozilla で開発され、現在は CNCF のサンドボックスプロジェクト[^cncf-sandbox] としてメンテナンスされています。
Flux、Terraform の provider、sops-nix など色々なツールが SOPS に対応してきており、とてもアツいので、ぜひこの機会に採用を検討してみてください。

## 参考

- [SOPS 公式ドキュメント](https://getsops.io/docs/)
- [getsops/sops (GitHub)](https://github.com/getsops/sops)
- [FiloSottile/age (GitHub)](https://github.com/FiloSottile/age)
- [Mic92/ssh-to-age (GitHub)](https://github.com/Mic92/ssh-to-age)
- [SOPS | CNCF](https://www.cncf.io/projects/sops/)
- [エンベロープ暗号化 | Google Cloud KMS](https://cloud.google.com/kms/docs/envelope-encryption?hl=ja)

[^dek-encryption]: age を利用する場合。KMS の場合は、KMS の中にある鍵で暗号化する
[^cncf-sandbox]: 初期段階だが、今後の発展が期待されるプロジェクトが対象
