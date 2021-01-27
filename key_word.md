## __init__(self, mode='english', loading_model=True)
載入 word2vec 模組，若不想使用 word2vec 則將 loading_model 設定為 False
mode 可選要載入英文模型還是中文模型，接受的字串為 'english', 'traditional_chinese'

## get_similarity(self, key_word, check_word)
回傳 key_word 與 check_word 的相似程度
key_word 放作為基準的字詞
check_word 放想檢驗相似度的對象