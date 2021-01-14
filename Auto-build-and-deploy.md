本範例使用[github actions](https://github.com/qqdog1/sbbet/actions)完成auto build and deploy  
於對應位置[(/.github/workflows/maven.yml)](https://github.com/qqdog1/sbbet/blob/main/.github/workflows/maven.yml)新增設定檔，github就會幫忙執行工作  

上述設定檔中  
設定工作會在main branch有異動後觸發  
<pre><code>on:
  push:
    branches: [ main ]
</pre></code>

會先執行 
<pre><code>mvn -B package --file pom.xml</pre></code>  

完成後會在到對應的AWS EC2上  
並在對應的位置呼叫shell  
<pre><code>working-directory: /home/ec2-user/sbbet
command: /bin/sh deploy.sh
</pre></code>

當ec2 build完docker image並啟動後  
自動更版就完成  

http://54.168.123.120:8080/swagger-ui/
