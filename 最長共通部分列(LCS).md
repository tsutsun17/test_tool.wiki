## 最長共通部分列(LCS)

文字列X, Yの連続とは限らない共通部分列の最長部分列

(例)

{TCCAGATGG}<br>
{TCACA}<br>
の場合は、<br>
{TCAA}

### [考え方]
文字列 X のn番目までの文字列を 
<img src="https://latex.codecogs.com/gif.latex?X_n"/>, 
 n番目の文字を
<img src="https://latex.codecogs.com/gif.latex?x_n"/>
と表す<br>
<img src="https://latex.codecogs.com/gif.latex?X_n"/>,
<img src="https://latex.codecogs.com/gif.latex?Y_m"/>
を考える。<br>

1. <img src="https://latex.codecogs.com/gif.latex?x_n=y_m"/><br>
     <img src="https://latex.codecogs.com/gif.latex?x_{n-1}"/> と <img src="https://latex.codecogs.com/gif.latex?y_{m-1}"/> のLCSに<img src="https://latex.codecogs.com/gif.latex?x_n"/>を連結したものがLCS

2. <img src="https://latex.codecogs.com/gif.latex?x_n\neq&space;y_m"/><br>
     <img src="https://latex.codecogs.com/gif.latex?x_{n-1}"/> と <img src="https://latex.codecogs.com/gif.latex?y_m"/>のLCS、<img src="https://latex.codecogs.com/gif.latex?x_n"/> と <img src="https://latex.codecogs.com/gif.latex?y_{m-1}"/>のLCSの長い方

つまり<br>

<img src="https://latex.codecogs.com/gif.latex?c[i][j]:="/> <img src="https://latex.codecogs.com/gif.latex?X_i"/> と <img src="https://latex.codecogs.com/gif.latex?Y_j"/> のLCSの長さ<br>
とすると<br>

<img src="https://latex.codecogs.com/gif.latex?c[i][j]&space;=&space;\begin{cases}&space;0&space;&&space;(i=0\,or\,&space;j=0)&space;\\&space;c[i-1][j-1]&plus;1&space;&&space;(x_i=y_i)\\&space;max(c[i-1][j],&space;c[i][j-1])&space;&&space;(x_i\neq&space;y_j)&space;\end{cases}" />

### コード
```
int LCS(string X, string Y){
    int c[N+1][N+1];
    int m = X.size(), n = Y.size();
    int maxl = 0;
    X = ' ' + X;    // X[0] に空白を挿入
    Y = ' ' + Y;    // Y[0] に空白を挿入

    for(int i=0; i<=m; i++) c[i][0] = 0;
    for(int j=1; j<=n; j++) c[0][j] = 0;

    for(int i=1; i<=m; i++) {
        for(int j=1; j<=n; j++){
            if(X[i]==Y[j]){
                c[i][j] = c[i-1][j-1] + 1;
            }else{
                c[i][j] = max(c[i-1][j], c[i][j-1]);
            }
            chmax(maxl, c[i][j]);
        }
    }
    return maxl;
}
```