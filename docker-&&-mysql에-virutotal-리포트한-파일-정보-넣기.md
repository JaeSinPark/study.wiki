
# Docker && mysql에 virutotal 리포트한 파일 정보 넣기

## 목차

### 1. docker

   - docker의 설명
   - 설치 방법

### 2. mysql 이미지 설치후 사용

   - 설치하기
   - 설치 후 사용하기

### 3. workbench로 mysql 연결확인하기

   - workbench 설치 및 확인

### 4. mysql에 값넣을 프로그램 만들기

   - 소스 작성

## 내용

### docker란?
  - Docker는 Linux 기반의 Container RunTime 오픈소스인데 비슷한 개념으로는 Virtual Machine이 있다.
    Virtual Machine과 공통점은 각각 host os위에 docker engine, Hypervisor(예 - vmware.. 등)을 통해
    사용한다는 점은 같다. 하지만 차이점은 사용할 os를 Virtual Machine에는 모두 포함하는 것이고
    Docker에는 현재 다른 부분의 os만이 패킹되어 있다는 점에서 차이점이 난다.

  - [docker download](https://www.docker.com/docker-windows)에서 윈도우용 docker를 설치하는 url이므로 바로 설치할 수 있다.
    우분투, mac, centos, debian 등... 여러 os를 지원하기에 편하게 사용할 수 있다.

### mysql 이미지 설치후 사용
  
 ![](https://github.com/JaeSinPark/study/blob/master/mysql_image.PNG?raw=true)

#### 1. search 부분에 mysql을 입력후 이미지를 다운 받는다.

 ![](https://github.com/JaeSinPark/study/blob/master/mysql_setting.PNG?raw=true)

#### 2. 위 그림과 같이 환경변수에 MYSQL_ROOT_PASSWORD를 좌변에 넣고 우변에 값을 넣어준다. 이 부분은 ROOT의 비밀번호가 된다. 

    1. 그 후 Docker 터미널에서 docker run --name my-container-name -e MYSQL_ROOT_PASSWORD=my-secret-pw -d mysql/mysql-
       server:tag를 입력하는데 my-container-name 부분은 필자는 mysql이 이름이고 MYSQL_ROOT_PASSWORD는 아까 입력했던 비밀번호이
       다. 그리고 tag부분이 있는데 이것은 mysql 버전을 입력하면 되겠다. 입력이 되면 mysql 서버가 시작이된다. 

    2. 그 다음 docker exec -it my-container-name mysql -uroot -p (my-container-name은 mysql(필자는)을 입력하면 mysql command 
   line에 들어갈 수 있다.

#### 3. mysql 사용

    1. 우선 mysql에 virutotal 이라는 db를 만든 후 (create datebase DB이름(virutotal)) table도 anti_file 이름으로 만들었다.

    2. 테이블을 만들기 전에 사용할 db를 지정해야한다.(use DB이름(virutotal)) 필자는 우선 5개의 값을 넣을 것이다.

    3. 우선 (create table TABLE이름(anit_file) (이름 타입, 이름 타입...   ) )으로 만드는데 
        (파일 이름 varchar(), sha256 varchar(), 안티바이러스 걸린 수 int, 원본 파일 longblob, 결과로 나온 엑샐파일 longblob)
        으로 만들었다.

### 3. workbench로 mysql 연결확인하기
  ![](https://github.com/JaeSinPark/study/blob/master/workbench.PNG?raw=true)

#### 1. 위 이미지와 같이 설치를 한다.

  ![](https://github.com/JaeSinPark/study/blob/master/connect_to_database.PNG?raw=true)

#### 2. connect database에서 mysql을 연결할 수 있는데 위와 같이 입력을 한다. hostname과 port를 확인해야하는데

  ![](https://github.com/JaeSinPark/study/blob/master/ip_port_check.PNG?raw=true)

#### 3. setting부분에서 hostname과 ports 칸에서 확인할 수 있다.

  ![](https://github.com/JaeSinPark/study/blob/master/connect_check.png?raw=true)

#### 4. 위 그림을 보면 mysql에 연결이 되어 있는것을 확인할 수 있다. workbench를 이용해서 쿼리문도 날릴 수 있지만 우리의 목적은 툴
    을 만드는 것이기 때문에 소스를 짜보기로 하자.

### 4. mysql에 값넣을 프로그램 만들기

#### 1. 소스목적
   - openFileDialog를 이용해서 파일을 선택한다. 선택 후 같은 파일의 이름이 들어가있는 xls파일을 찾아내어 그값을
     mysql에 넣는 소스를 작성한다. filename, hash, anti갯수는 엑샐파일의 이름에 저장하여었다.

#### 2. 소스작성

    FileStream scanfile;
    FileStream reportfile;
    string strConn = "Server=192.168.99.100;Port=32774;Database=virutotal;Uid=root;Pwd=1111;";
    string filename_exe = "";
    string filename = "";
    MySqlConnection conn = new MySqlConnection(strConn);
    string path = "";
    string sha256 = "";
    int anti_count = 0;
    if (openFileDialog1.ShowDialog() == System.Windows.Forms.DialogResult.OK) //넣을 파일 지정하기
    {
        filename_exe = openFileDialog1.FileName.Substring(openFileDialog1.FileName.LastIndexOf('\\') + 1);
        path = openFileDialog1.FileName.Substring(0, openFileDialog1.FileName.LastIndexOf('\\') + 1);
        filename = filename_exe.Substring(0, filename_exe.LastIndexOf('.'));
        }
    else
        return;
    DirectoryInfo dir_info = new DirectoryInfo(path); //지정한 파일의 디렉토리 정보 얻기
    foreach(var file in dir_info.GetFiles()) // 지정 폴더에 원하는 파일 찾기
    {
        if(file.Name.IndexOf(filename)==0&&file.Extension==".xls") //이름이 포함되어있는지&&확장자가 엑샐파일인지
        {                    
            string[] values = file.Name.Split('_');
            int anti_num = int.Parse(values[2].Substring(0, values[2].IndexOf('.')));
            scanfile = new FileStream(path+filename_exe, FileMode.Open, FileAccess.Read); //원본 파일
            reportfile= new FileStream(path + file.Name, FileMode.Open, FileAccess.Read); //엑샐 파일
            byte[] scan_bytes = new byte[scanfile.Length];
            byte[] repot_bytes = new byte[reportfile.Length];
            int numBytesToRead_scan = (int)scanfile.Length;
            int numBytesToRead_report = (int)reportfile.Length;
            int numBytesRead = 0;
            string sql;
            scanfile.Read(scan_bytes, numBytesRead, numBytesToRead_scan); //scan_bytes에 담기
            reportfile.Read(repot_bytes, numBytesRead,numBytesToRead_report); //report_bytes에 담기
            conn.Open();
            sql = "INSERT INTO anti_file (filename, hash, anti, scanfile, reportfile) VALUES ('" + filename_exe + "', '" + 
            values[1] + " '," + anti_num + ",'"+ scan_bytes+"','"+ repot_bytes+"')";
            MySqlCommand cmd = new MySqlCommand(sql, conn);
            cmd.ExecuteNonQuery();
            break;
        }
    }
    conn.Close();

### 실행결과
![](https://github.com/JaeSinPark/study/blob/master/result_check.png?raw=true)