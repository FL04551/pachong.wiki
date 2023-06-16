
import csv
import pprint
import requests


if __name__ == '__main__':
    f = open('数据信息.csv',mode='a',encoding='utf-8-sig',newline='')
    csv_write = csv.DictWriter(f,fieldnames=[
        '标签',
        '查看数量',
        '生成图像',
        '详情页',
        '详情页JSON',
    ])
    csv_write.writeheader() # 写入表头
    url = 'https://openart.ai/api/preset/list?cursor='
    headers = {
        'User-Agent':'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36'
    }

    response = requests.get(url=url,headers=headers)
    # pprint.pprint(response.json())
    result = response.json()['items']
    for index in result:
        # pprint.pprint(index)
        index_url = f'https://openart.ai/presets/{index["id"]}'
        index_url_json = f'https://openart.ai/api/preset/posts?preset_id={index["id"]}&sort_by=latest&cursor='
        response_second = requests.get(url=index_url_json,headers=headers)
        # pprint.pprint(response_second.json())
        result2 = response_second.json()['items']
        for index2 in result2:
            # pprint.pprint(index2)
            dit2 = {
                '用户名':index2['userProfile']['name'],
                '文案':index2['prompt']
            }
            print('第二页获取的数据:',dit2)
            # break
        dit = {
            '标签':index['title'],
            '查看数量':index['stats']['view_count'],
            '生成图像':index['stats']['gen_count'],
            '详情页':index_url,
            '详情页JSON':index_url_json
        }
        csv_write.writerow(dit)
        print('第一页获取的数据:',dit)
        # break
