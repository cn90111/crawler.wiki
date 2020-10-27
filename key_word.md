## __init__(self, loading_model=True)
載入 word2vec 模組，若不想使用 word2vec 則將 loading_model 設定為 False

## get_similarity(self, key_word, check_word)
回傳 key_word 與 check_word 的相似程度
key_word 放作為基準的字詞
check_word 放想檢驗相似度的對象