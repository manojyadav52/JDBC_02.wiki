Welcome to the JDBC_02 wiki!

JDBC part 2 Connect to JDBC with java,with mysql




package a.b.c;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

public class MyFisrt {
	
	final static String JDBC_Driver="com.mysql.jdbc.Driver";
	final static String DB_URL="jdbc:mysql://localhost/";
	
	final static String user="root";
	final static String pass="";

	public static void main(String[] args) throws ClassNotFoundException, SQLException {
		
		Connection conn=null;
		Statement stmt=null;
				
		
		Class.forName(JDBC_Driver);
		System.out.println("Conncecting Database");
		
		conn=DriverManager.getConnection(DB_URL,user,pass);
		System.out.println("creating database");
		
		stmt=conn.createStatement();
		String sql="create database Employee";
	
		stmt.executeUpdate(sql);
		System.out.println("databse has been created");
		
		
		

	}

}

