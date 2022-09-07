st=>start: 开始
op=>operation: 筛选
op1=>operation: 优秀
op2=>operation: 良好
op3=>operation: 及格
cond=>condition: 判断(是或否及格?)
para=>parallel: 成绩分等
e1=>end: 修完学分
e2=>end: 补考
st->op->cond
cond(yes,bottom)->para
para(path1, right)->op1->e1
para(path2, left)->op2->e1
para(path3, bottom)->op3->e1
cond(no)->e2
