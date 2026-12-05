# Sorcery! ParaTranz 翻译辅助脚本

此脚本为Paratranz平台Sorcery!项目的翻译辅助脚本，当前的模版句已经测试过可用，翻译时优先在模版句文件里翻译，可以调整语序，比较方便。
当前的做法是：在一个模版句组中，连续不变的普通文本合并进母模板骨架，遇到 sequence / cycle / random / condition / tag / divert 等动态节点，就抽成一个语义占位槽位 ⟦Name:NN⟧；遇到共享 BuildingBlock 调用，在父句中保留不透明槽位，定义体单独成树。
译者在骨架里可以自由调换 ⟦Name:NN⟧ 的先后顺序，也可以增、删、改写固定连接词。

You drop into a defensive crouch ⟦BehindYourShield:01⟧. ⟦TheMonster:02⟧ is perhaps the most fearsome opponent you have so far encountered.\
长得类似上面这样带有⟦ABCD:01⟧槽位的句子是模版句，模版句由槽位和固定文本构成，其中类似⟦Name:NN⟧为槽位，即ink中的leaf结构（在ink语法里写成类似{a|b}），剩余的文本如 You drop into a defensive crouch 为固定文本。固定文本可以随意更改、增加或删除（槽位之间的空格也是固定文本，也可以删除），槽位可以交换，但不能减少槽位，ParaTranz平台可以开启自动校验。\
槽位中的leaf文本会在后续词条里逐级展开，有很多句子会有槽位叠槽位的情况，需要自己忍受一下。

例如，上面的句子You drop into a defensive crouch ⟦BehindYourShield:01⟧. ⟦TheMonster:02⟧ is perhaps the most fearsome opponent you have so far encountered.\
可以翻译成：\
你⟦BehindYourShield:01⟧。这个⟦TheMonster:02⟧恐怕是你迄今为止遇到的最可怕的对手。\
也可以翻译成：\
这个⟦TheMonster:02⟧恐怕是你迄今为止遇到的最可怕的对手。你⟦BehindYourShield:01⟧。\
或是\
你迄今为止遇到的最可怕的对手⟦TheMonster:02⟧⟦BehindYourShield:01⟧。

主文本（正文）同样可以随意更换模版句中模版顺序，固定文本也可以随意更改，含有buildingblock/bb键值的内容建议少改动，目前还没彻底弄明白。
