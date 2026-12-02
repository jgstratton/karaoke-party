### Commands

```bash
sam build --use-container
sam deploy --guided
sam local invoke DownloadSongFunction -e event.json
```

```bash
aws ecr get-login-password --region YOUR_REGION | docker login --username AWS --password-stdin ECR_URI

# build the image for AWS lambda function
docker build --platform linux/amd64 -t kp-download-song-local .

# test the docker image locally
docker run --platform linux/amd64 -d -v ~/.aws-lambda-rie:/aws-lambda -p 9000:8080 --entrypoint /aws-lambda/aws-lambda-rie kp-download-song-local /usr/local/bin python -m awslambdaric lambda_function.handler

# tag the local image
docker tag kp-download-song-local ECR_URI

# push image
docker push ECR_URI:song-download-latest

# update cookies instructions
1. open incognito with throw away google account
2. log into youtube
3. in same tab navigate to www.youtube.com/robots.txt
4. Use extension to copy cookies and close window
5. update cookies.txt in repo
6. sam build --use-container
7. sam deploy --guided
```
