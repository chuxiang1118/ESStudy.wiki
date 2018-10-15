
https://elasticsearch.cn/question/2337
es如果采用的是标准的分词器，则会将你的内容分成了一个一个的字，这样查询的时候  需要采用matchparse查询（查询分词），他将先把你查询的“一条”变成“一”和“条”再进行查询。