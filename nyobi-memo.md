# 3-2 [Node.js](https://www.nnn.ed.nico/courses/1425/chapters/18587)

## winpty を省略する方法
> この場合、次のコマンドを実行すれば、winpty を省略できます。  
> `echo 'exec winpty bash' >> ~/.bash_profile`  
> このコマンドを実行することで、bash そのものを winpty をつけて実行できるため、Docker コンテナを起動する際に winpty をつける必要がなくなります。  