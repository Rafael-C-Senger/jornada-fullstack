Por que usamos NOde.js e Nginx em estágios diferentes?
Usamos o Node.js apenas para criar os script, mas ele não é necessário para a o sistema em produção.
O Nginx é o suficiente para o rodar o servidor.

Diferença entre imagem e container.
A imagem contêm tudo que é necessário para que a aplicação funcione, mas não executa nada, como se fosse um backup.
O container é uma imagem sendo executada. Possuí memoria RAM e interage através de portas. Uma imagem pode criar vários conteiners.
