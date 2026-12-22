# Relatório - Coelinhos do Brasil

> [!CAUTION]
> - Lembre-se que você <ins>**não pode utilizar ferramentas de IA para
>   escrever este relatório**</ins>

## Dados do aluno

- **Cartão UFRGS**: <mark>`600986`</mark>
- **Nome**: <mark>`André Torquato Pedreira`</mark>

## Passos que eu segui para resolver o problema especificado (em formato de *"prompt"*)

> [!IMPORTANT]
> - Coloque aqui todas as informações necessárias para que alguém
>   (pessoa ou ferramenta de IA) possa reproduzir os seus passos para
>   solucionar o problema
> - Escreva em formato imperativo, como se fosse um *prompt* com as
>   instruções a serem seguidas na solução do problema
> - Seja objetivo e conciso: quanto *menos palavras* você utilizar,
>   melhor
> - Seja técnico e use terminologia adequada: assuma que quem irá ler
>   os seus passos possui conhecimento de Ciência da Computação e
>   Computação Gráfica
> - Caso você queira incluir informações "longas" (como algum *prompt*
>   grande usado com alguma ferramenta de IA), crie arquivos à parte e
>   adicione links no texto (por exemplo, crie o arquivo `PROMPTS.md`
>   e adicione um link markdown `[os prompts detalhados estão
>   aqui](PROMPTS.md)`)
> - Novamente, lembre-se que você *não pode utilizar ferramentas
>   de IA para escrever este relatório*

Defina três principais trajetórias para os coelhos utilizados na solução do problema: 24 coelhos verdes percorrerão uma trajetoria retangular, em seu interior, 14 coelhos amarelos percorrerão uma trajetória em formato de losango , em seu interior, 8 coelhos azuis percorrerão uma trajetória circular.

A trajetória em formato de losango e retângulo deve possuir uma suavização (curva suave) quando um coelho passar por suas quinas, portanto utilize uma curva de Bezier quadrática para satisfazer esse objetivo em seu código.

## Principais dificuldades encontradas durante o desenvolvimento (formato livre)

<mark>Foi difícil conseguir replicar a suavidade da descida dos coelhos representados no vídeo de modelo e conseguir replicar o exato moviemnto do balanço do coelho ao longo de sua animação de pulo.  </mark>

## Você acha que conseguiu resolver o problema de forma adequada?

<mark>Por falta de tempo, não pude concluir com perfeição a descida suavizada do coelho em sua animação de pulo, porém considerando todo o trabalho acho que resolvi a maior parte dos problemas de forma adequada.</mark>

## Se você quiser compartilhar mais alguma coisa, coloque aqui:

<mark>`Houve uma diferença muito sutil no contraste da iluminação utilizada pelo meu modelo e o modelo do vídeo. Mesmo assim, tentei deixar o mais parecido possível ajustando pequenas variáveis de iluminação no fragment shader.`</mark>

## Se você possui alguma sugestão para o professor sobre esta atividade, coloque aqui:

<mark>`<preencher>`</mark>
