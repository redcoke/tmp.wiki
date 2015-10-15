### AWS Code Deploy


- CodeCommitはEC2のアップデート時にELBから一旦取り外したり、複数のAvailability Zoneに配置されたEC2群の高い可用性を失わないようにデプロイプロセスを進めてくれたりと、AWS上でのベストプラクティスが失わないようにケアをしてくれます。

- link  
http://aws.typepad.com/aws_japan/2014/11/new-aws-tools-for-code-management-and-deployment.html

### AWS CLI(Command Line Interface)

- link  
https://aws.amazon.com/jp/cli/


### Amazon Redshift

- 従来の製品よりもテラバイトあたりの価格が10分の1以下（2012年発表当時）
- 通常のPostgreSQL用ドライバやJDBC/ODBCで接続することができる

### Lambdaへのデプロイの簡易化

- Kappa: AWS Lambdaへのデプロイを容易化する  
http://www.infoq.com/jp/news/2015/01/kappa-lambda

### Lambda 

- LambdaFAQ  
https://aws.amazon.com/jp/lambda/faqs/

- AWS Lambda 関数はどのように管理すればよいですか?  
AWS Lambda コンソールのダッシュボードを使用して簡単に Lambda 関数をリスト化、削除、更新、モニタリングできます。  
 **AWS CLI および AWS SDK を使用して Lambda 関数を管理することもできます。**   
詳しくは、Lambda Developers Guide をご覧ください。

### AWS CLI

- 黒い画面は怖くない、AWS CLI入門  
http://blog.serverworks.co.jp/tech/2015/06/11/howto-aws-cli/

- AWS CLIはBoto Coreライブラリで書かれたPython製のツール

- AWS CLI のインストールと設定  
http://docs.aws.amazon.com/ja_jp/kinesis/latest/dev/kinesis-tutorial-cli-installation.html

- 【AWS】CLIの初期設定について（認証情報とコマンド補完）
http://www.task-notes.com/entry/20141026/1414322858

#### install and config

    $ curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"
    $ python get-pip.py
    $ pip install awscli

    $ aws configure
    AWS Access Key ID [None]: xxxx
    AWS Secret Access Key [None]: xxxx
    Default region name [None]: ap-northeast-1
    Default output format [None]: json
