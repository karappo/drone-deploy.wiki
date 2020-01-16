1. SSH鍵の再作成 `ssh-keygen -t rsa -b 4096 -f ~/Desktop/ssh_key -C 'project_name@drone.your.domain'`
2. Secretsの設定
  1. Githubのリポジトリ > Settings > Secrets
  2.  SSH_KEYを作成し、`~/Desktop/ssh_key`をコピペ（最後の空行を誤って削除しないように注意）
  3.  KNOWN_HOSTSを作成し、下記をコピペ（最後の空行を忘れないように注意）
    - 1. ローカルマシンでdeploy先のサーバーにsshし
    - 自分の `~/.ssh/known_hosts` の該当部分をコピー
1. .github/workflows/deploy.yml を作成
  - Sageのプロジェクトはこちらを参照