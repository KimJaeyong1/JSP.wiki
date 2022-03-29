### 1. JDBC 드라이브 인스턴스 생성<br>
 `Class.forName("Driver_Name");`

### 2. JDBC 드라이버 인스턴스를 통해 DBMS에 대한 연결 생성<br>
 `Connection con = DriverManager.getConnection("DBURL", "Account ID", "Acocunt PW");`

### 3. Statement 생성<br>
 `Statement stmt = conn.createStatement();`

### 4. 질의문 실행 / ResultSet으로 결과 받음<br>
 `ResultSet rs = stmt.executeQuery("SELECT * FROM ...");`

### 5. ResultSet 해지<br>
 `rs.close();`

### 6. Statement 해지<br>
 `stmt.close();`

### 7. Connection 해지<br>
 `con.close();`

