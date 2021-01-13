api文件部分使用springfox-boot-starter  
是一個直接寫在程式內  
並於啟動後產生一個文件頁面的套件  

文件的實作位於各個controller的每個API上  

這個方式的優點是當程式異動時  
文件上多數的欄位都會一併更動(除了description)  
減少開發在修改API後還有一次修改文件的工  
但相較之下controller的程式碼就會多一大包  

另外使用這個方式  
可以直接在swagger上的try it out直接使用api  
可以直接使用所有api  

http://127.0.0.1:8080/swagger-ui/

AWS上位置  
http://54.168.123.120:8080/swagger-ui/