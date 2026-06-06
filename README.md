CREATE DATABASE student_db;
USE student_db;

CREATE TABLE student_results (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    marks VARCHAR(50), -- Stores marks as a string string like "85, 90, 75"
    total INT,
    grade VARCHAR(5)
);
import java.sql.*;
import java.util.HashMap;
import java.util.Map;

public class StudentResultSystem {
    s
    private static final String URL = "jdbc:mysql://localhost:3306/student_db";
    private static final String USER = "root"; 
    private static final String PASSWORD = "password"; 

    public static String calculateGrade(int total) {
        double average = total / 3.0;
        if (average >= 80) return "A+";
        else if (average >= 70) return "A";
        else if (average >= 60) return "B";
        else if (average >= 50) return "C";
        else if (average >= 40) return "D";
        else return "F";
    }

   
    public static void displayAllRecords() {
        String selectSQL = "SELECT * FROM student_results";

        System.out.println("\n--- Fetching Records from Database ---");
        System.out.printf("%-5s | %-15s | %-12s | %-6s | %-5s\n", "ID", "Name", "Marks", "Total", "Grade");
        System.out.println("-------------------------------------------------------------");

        try (Connection conn = DriverManager.getConnection(URL, USER, PASSWORD);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(selectSQL)) {

            while (rs.next()) {
                int id = rs.getInt("id");
                String name = rs.getString("name");
                String marks = rs.getString("marks");
                int total = rs.getInt("total");
                String grade = rs.getString("grade");

                System.out.printf("%-5d | %-15s | %-12s | %-6d | %-5s\n", id, name, marks, total, grade);
            }
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }

    public static void main(String[] args) {
      
        String[] studentNames = {"Alice", "Bob", "Charlie"};


        HashMap<Integer, Integer[]> studentData = new HashMap<>();
        studentData.put(101, new Integer[]{85, 90, 78}); // ID: 101
        studentData.put(102, new Integer[]{65, 70, 60}); // ID: 102
        studentData.put(103, new Integer[]{45, 55, 40}); // ID: 103

        String insertSQL = "INSERT INTO student_results (id, name, marks, total, grade) VALUES (?, ?, ?, ?, ?)";

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            
            try (Connection conn = DriverManager.getConnection(URL, USER, PASSWORD);
                 PreparedStatement pstmt = conn.prepareStatement(insertSQL)) {
                
                System.out.println("Database connected successfully. Inserting records...");
                
                int index = 0;
               
                for (Map.Entry<Integer, Integer[]> entry : studentData.entrySet()) {
                    int id = entry.getKey();
                    Integer[] marks = entry.getValue();
                    String name = studentNames[index]; 

                    int total = 0;
                    StringBuilder marksString = new StringBuilder();
                    for (int i = 0; i < marks.length; i++) {
                        total += marks[i];
                        marksString.append(marks[i]);
                        if (i < marks.length - 1) marksString.append(", ");
                    }
                    String grade = calculateGrade(total);

                   
                    pstmt.setInt(1, id);
                    pstmt.setString(2, name);
                    pstmt.setString(3, marksString.toString());
                    pstmt.setInt(4, total);
                    pstmt.setString(5, grade);
                    
                    pstmt.executeUpdate();
                    index++;
                }
                System.out.println("All records inserted successfully!");

            }
        } catch (ClassNotFoundException e) {
            System.out.println("MySQL Driver not found!");
            e.printStackTrace();
        } catch (SQLException e) {
            System.out.println("Database operation error!");
            e.printStackTrace();
        }

        displayAllRecords();
    }
}
