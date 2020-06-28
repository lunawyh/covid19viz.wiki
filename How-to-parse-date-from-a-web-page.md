1. parsing a date from a web page 

c_tree = html.fromstring(page_content)

se_dates = c_tree.xpath('//span[@id="updatedDate"]/text()')

2.