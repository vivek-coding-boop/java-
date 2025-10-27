import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class LoginServlet extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();
        String username = request.getParameter("username");
        String password = request.getParameter("password");
        if ("admin".equals(username) && "1234".equals(password)) {
            out.println("<h2>Welcome, " + username + "!</h2>");
            out.println("<a href='employee.html'>Go to Employee Records</a><br>");
            out.println("<a href='attendance.jsp'>Go to Attendance Portal</a>");
        } else {
            out.println("<h2>Invalid credentials. Please try again.</h2>");
        }
    }
}

import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
import java.sql.*;

public class EmployeeServlet extends HttpServlet {
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();
        String empid = request.getParameter("empid");
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/nimbusdb", "root", "password");
            Statement stmt = con.createStatement();
            ResultSet rs;
            if (empid != null && !empid.isEmpty()) {
                rs = stmt.executeQuery("SELECT * FROM Employee WHERE EmpID=" + empid);
            } else {
                rs = stmt.executeQuery("SELECT * FROM Employee");
            }
            out.println("<h2>Employee Records</h2>");
            out.println("<table border='1'><tr><th>EmpID</th><th>Name</th><th>Salary</th></tr>");
            while (rs.next()) {
                out.println("<tr><td>" + rs.getInt("EmpID") + "</td><td>" + rs.getString("Name") + "</td><td>" + rs.getDouble("Salary") + "</td></tr>");
            }
            out.println("</table>");
            out.println("<br><a href='login.html'>Back to Login</a>");
            con.close();
        } catch (Exception e) {
            out.println("<h3>Error: " + e.getMessage() + "</h3>");
        }
    }
}

import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;
import java.sql.*;

public class AttendanceServlet extends HttpServlet {
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();
        String studentId = request.getParameter("studentId");
        String date = request.getParameter("date");
        String status = request.getParameter("status");
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/nimbusdb", "root", "password");
            PreparedStatement ps = con.prepareStatement("INSERT INTO Attendance (StudentID, Date, Status) VALUES (?, ?, ?)");
            ps.setString(1, studentId);
            ps.setString(2, date);
            ps.setString(3, status);
            int i = ps.executeUpdate();
            if (i > 0) {
                out.println("<h2>Attendance submitted successfully!</h2>");
            } else {
                out.println("<h2>Failed to submit attendance.</h2>");
            }
            out.println("<br><a href='login.html'>Back to Login</a>");
            con.close();
        } catch (Exception e) {
            out.println("<h3>Error: " + e.getMessage() + "</h3>");
        }
    }
}

<?xml version="1.0" encoding="UTF-8"?>
<web-app>
  <servlet>
    <servlet-name>LoginServlet</servlet-name>
    <servlet-class>LoginServlet</servlet-class>
  </servlet>
  <servlet-mapping>
    <servlet-name>LoginServlet</servlet-name>
    <url-pattern>/LoginServlet</url-pattern>
  </servlet-mapping>
  <servlet>
    <servlet-name>EmployeeServlet</servlet-name>
    <servlet-class>EmployeeServlet</servlet-class>
  </servlet>
  <servlet-mapping>
    <servlet-name>EmployeeServlet</servlet-name>
    <url-pattern>/EmployeeServlet</url-pattern>
  </servlet-mapping>
  <servlet>
    <servlet-name>AttendanceServlet</servlet-name>
    <servlet-class>AttendanceServlet</servlet-class>
  </servlet>
  <servlet-mapping>
    <servlet-name>AttendanceServlet</servlet-name>
    <url-pattern>/AttendanceServlet</url-pattern>
  </servlet-mapping>
</web-app>

<!DOCTYPE html>
<html>
<head><title>User Login</title></head>
<body>
<h2>Login Form</h2>
<form action="LoginServlet" method="post">
  Username: <input type="text" name="username" required><br><br>
  Password: <input type="password" name="password" required><br><br>
  <input type="submit" value="Login">
</form>
</body>
</html>

<!DOCTYPE html>
<html>
<head><title>Employee Records</title></head>
<body>
<h2>Search Employee</h2>
<form action="EmployeeServlet" method="get">
  Enter Employee ID: <input type="text" name="empid">
  <input type="submit" value="Search">
</form>
<br>
<a href="login.html">Back to Login</a>
</body>
</html>

<!DOCTYPE html>
<html>
<head><title>Student Attendance</title></head>
<body>
<h2>Mark Attendance</h2>
<form action="AttendanceServlet" method="post">
  Student ID: <input type="text" name="studentId" required><br><br>
  Date: <input type="date" name="date" required><br><br>
  Status: 
  <select name="status" required>
    <option value="Present">Present</option>
    <option value="Absent">Absent</option>
  </select><br><br>
  <input type="submit" value="Submit">
</form>
<br>
<a href="login.html">Back to Login</a>
</body>
</html>

CREATE DATABASE nimbusdb;
USE nimbusdb;
CREATE TABLE Employee (EmpID INT PRIMARY KEY, Name VARCHAR(50), Salary DECIMAL(10,2));
CREATE TABLE Attendance (StudentID VARCHAR(20), Date DATE, Status VARCHAR(10));
