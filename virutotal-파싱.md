# virutotal 파싱 툴 만들기

## 목차

### 1. Virutotal이란?

### 2. Virutotal 파싱 툴 만들기 위한 준비

     * 환경 및 개발도구

     * mykey 획득하기

### 3. tool 목적

### 4. 소스 작성하기


## 내용

### 1. Virutotal 이란?

    * 악성코드의 유무를 판단해주는 웹 사이트로 여러 안티 바이러스 프로그램으롤 검사해준다.
      장점으로는 쉽고 간편하게 여러 소프트웨어를 이용해서 파일을 검사해주는 것이고 단점으로는 사용자 pc의 시스템은
      검사할 수가 없고 또한 파일은 크기 또한 제한되어 있다.

### 2. Virutotal 파싱 툴 만들기 위한 준비

    1. 개발환경: Windows 10 && 개발 언어: Python 3.6 버전

    2. key값 얻기

        * Virutotal 회원가입하기

        * key 값을 확인한다

![](https://github.com/JaeSinPark/study/blob/master/mykey.PNG?raw=true)

### 3. tool 목적

    * 폴더 내에 있는 모든 exe파일을 virutotal에서 검사한 후 결과 값들을 엑샐 파일에 저장하기

### 4. 소스작성

    import requests
    import urllib
    import json
    import xlwt
    import os


    my_key     = 'bf4522888f7b84655a67d6b731ef97f5fc349e8851489c93626dbcbadec92cd6'
    anti_count = 0
    vt_host       = 'www.virustotal.com'
    headers = {
      "Accept-Encoding": "gzip, deflate",
      "User-Agent" : "gzip,  My Python requests library example client or username"
      }
    scan_url   = 'https://www.virustotal.com/vtapi/v2/file/scan'
    report_url = 'https://www.virustotal.com/vtapi/v2/file/report'
    filenames = os.listdir(os.getcwd()) // 파일이 존재하는 디렉토리 위치 얻기
    file_list = []
    for filename in filenames: 
       if(filename.find('.exe')!=-1): //exe파일 판별하기
           file_list.append(filename) 

    for file_check in file_list: // 모든 exe파일 scan후 report한 정보 엑샐파일 만들기
        wbk = xlwt.Workbook()
        file_dir = os.getcwd()
        file_name = file_check
        sheet=wbk.add_sheet(file_name)


        sheet.col(0).width = 256*25
        sheet.col(1).width = 256*20
        sheet.col(2).width = 256*15
        sheet.col(3).width = 256*40


        params = {'apikey': my_key}
        files = {'file': (file_name, open(file_dir+'\\'+file_name, 'rb'))}
        response = requests.post(scan_url , files=files, params=params)
        scan_response = response.json()

        sheet.write(1,0,'Vaccine')
        sheet.write(1,1,'VerSion')
        sheet.write(1,2,'Update')
        sheet.write(1,3,'Detect')
        sheet.write(0,0,'sha256')

        sheet.write_merge(0,0,1,3,scan_response['sha256'])
        params2 = {'apikey': my_key, 'resource': scan_response['sha256']} //리소스 부분은 md5, sha256등 가장최근에 등록된 
        파일 정보를 가져온다
        report_response = requests.get(report_url,params=params2, headers=headers)
        json_response = report_response.json()
        key =json_response['scans'].keys()
        key_count = 2
        for i in key: //값 집어넣기
            sheet.write(key_count,0,i)
            sheet.write(key_count,1,json_response['scans'][i]['version'])
            sheet.write(key_count,2,json_response['scans'][i]['update'])
            if(json_response['scans'][i]['result']==None):
                sheet.write(key_count,3,'None')
            else:
                sheet.write(key_count,3,json_response['scans'][i]['result'])
                anti_count=anti_count+1
        save_name=file_name.split('.')

        wbk.save(save_name[0]+'_'+scan_response['sha256']+'_'+str(anti_count)+'.xls')

