## __init__(self, url, headers=None, proxies=None)
url 傳入目標網址，設定完成後可於 set_url 更改要爬的目標網址
headers 傳入User-Agent可進行使用者代理欺騙、傳入Cookie可以用登入狀態進行爬蟲
proxies 如果要爬取暗網內容，需要將代理設定為 sock5

## set_url(self, url) / get_url(self, url)
設定/取得當前將爬取的網址

## get_response(self)
獲得當前設定網址的 response

## get_select_element_list(self, select_tag, full_text=None)
獲得符合指定條件所抓取回來的所有元素
select_tag 設定要以甚麼 html tag 來分析 full_text 以抓取內容
full_text 設定抓取範圍，傳入類別為字串，如果不傳入，將使用當前 url 的所有 html 來分析

## get_next_element(self, element, neighbor_tag)
獲得傳入元素之下符合條件的元素
element 需傳入單個元素，以 get_select_element_list 拿到所有元素後，請以 for 單獨取出

## need_login(self, select_tag, full_text=None)
檢測是否需要登入
select_tag 設定抓取登入按鈕所需的 html
full_text 設定抓取範圍，傳入類別為字串，如果不傳入，將使用當前 url 的所有 html 來分析

## login(self, login_url, login_parameter)
發出 post 登入請求(我沒有使用此方法，不確定可行性，我都直接用 cookie 來登入)
login_url 要發出登入請求的網址
login_parameter post 需夾帶的內容

## remove_html(self, select_tag, full_text=None)
刪除指定條件的 html，並回傳 BeautifulSoup
select_tag 設定 html tag 以抓取將要刪除的範圍
full_text 設定抓取範圍，傳入類別為字串，如果不傳入，將使用當前 url 的所有 html 來分析

