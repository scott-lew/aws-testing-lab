# Commands ran on Windows WSL

## Install AWS CLI

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
/usr/local/bin/aws --version
```

## Install AWS CDK

```bash
sudo apt install nodejs npm
sudo npm install -g aws-cdk
cdk --version
```

## Init new CDK project

```bash
cdk init app --language typescript
```

## Disable telemetry

```bash
cdk cli-telemetry --disable
cdk synth --no-version-reporting
cdk acknowledge 34892
cdk acknowledge 34635
```