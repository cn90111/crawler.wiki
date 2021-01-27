## init(self, mode='english')
可選擇將以何種語言模式進行語意切割  
mode 可填入 'traditional_chinese', 'english', 'simplified_chinese'  

## get_sentence(self, text)
將文章自動斷句後並回傳  
text 為需要斷句的文本  
僅能在英文模式下執行  

## get_word(self, text)
將自動斷詞後並回傳  
text 為需要斷詞的句子  

## translate(self, word, from_lang, to_lang='english')
將 word 翻譯為指定語言  
from_lang 為 word 所用的語言、to_lang為想要翻譯為什麼語言  
此功能需要有網路才能使用

## is_english(self, word):
檢測 word 是否為英文
