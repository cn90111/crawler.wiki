# 建構子

## __init__(self, url, headers=None, proxies=None)
url 傳入目標網址  
headers 傳入 User-Agent 可進行使用者代理欺騙、傳入 Cookie 可以用登入狀態進行爬蟲  
proxies 如果要爬取暗網內容，需要將代理設定為 sock5  
上述內容初始化後可用 set function 更改

# Set function

## set_url(self, url) / get_url(self)
設定 / 取得當前將爬取的網址  

## set_headers(self, headers) / get_headers(self)
設定 / 取得當前將使用的 headers  

## set_proxies(self, proxies) / get_proxies(self)
設定 / 取得當前將使用的 proxies  

# 爬蟲相關指令 (BeautifulSoup)
指令細部說明：https://www.crummy.com/software/BeautifulSoup/bs4/doc.zh/

## get_response(self, url=None)
獲得當前已設定網址的 response  
也可藉由傳入 url 獲得指定 url 的 response  

## get_select_element_list(self, select_tag, full_text=None)
獲得符合指定條件所抓取到的所有元素  
select_tag 設定要以甚麼 html tag 來解析 full_text 以抓取符合條件的內容   
full_text 設定抓取範圍，傳入類別為字串，如果不傳入，將從當前所設定的 url 中取得 html 來解析  

## get_parent(self, element)
獲得傳入元素的父級元素  
element 需傳入單個元素  

## get_previous_element(self, element)
獲得傳入元素的上一個將會被解析的對象  
element 需傳入單個元素  

## get_previous_sibling(self, element)
獲得傳入元素的上一個同級元素  
element 需傳入單個元素  
與 get_previous_element 相異之處：https://www.crummy.com/software/BeautifulSoup/bs4/doc.zh/#next-element-previous-element  

## get_next_element(self, element, neighbor_tag=None)
獲得傳入元素的下一個符合條件的元素，若無條件則回傳下一個元素  
element 需傳入單個元素  
neighbor_tag 為傳入條件，傳入類別為字串  

## need_login(self, select_tag, full_text=None)
檢測是否需要登入，將回傳布林值  
select_tag 設定抓取登入按鈕所需的 html  
full_text 設定抓取範圍，傳入類別為字串，如果不傳入，將使用當前 url 的所有 html 來分析  

## login(self, login_url, login_parameter)
發出 post 登入請求(我沒有使用此方法，不確定可行性，建議使用 cookie 或以 splinter 操控瀏覽器來登入)  
login_url 要發出登入請求的網址  
login_parameter post 需夾帶的內容  

## remove_html(self, select_tag, full_text=None)
刪除指定條件的 html，並回傳 BeautifulSoup  
select_tag 設定 html tag 以抓取將要刪除的範圍  
full_text 設定抓取範圍，傳入類別為字串，如果不傳入，將使用當前 url 的所有 html 來分析  