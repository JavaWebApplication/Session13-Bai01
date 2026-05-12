Phần 1 - Phân tích: Vai trò của Dialect và Auto-table generation
1. Tại sao thiếu hibernate.dialect khiến Hibernate không thể khởi động?

Ngôn ngữ riêng biệt: Dù SQL là ngôn ngữ chung, nhưng mỗi hệ quản trị cơ sở dữ liệu (DBMS) lại có những biến thể (Dialect) riêng. Ví dụ: Cách MySQL xử lý phân trang (LIMIT) khác hoàn toàn với SQL Server (TOP hoặc OFFSET/FETCH).

Bộ thông dịch: hibernate.dialect đóng vai trò là "bộ thông dịch". Nếu không có nó, Hibernate sẽ không biết phải dịch các câu lệnh HQL (Hibernate Query Language) hoặc các thao tác Object sang cú pháp SQL cụ thể nào, dẫn đến lỗi khởi động ngay lập tức.

2. Thuộc tính nào giúp Hibernate tự động tạo bảng?

Đó chính là thuộc tính hibernate.hbm2ddl.auto.

Thuộc tính này nhận các giá trị chính:

create: Xóa bảng cũ và tạo lại bảng mới mỗi khi ứng dụng khởi động.

update: Đây là giá trị ní cần. Nó sẽ đối soát giữa các Java Class (Entity) và Database; nếu bảng chưa có (như medicines hay prescriptions), nó sẽ tự động chạy câu lệnh CREATE TABLE để tạo mới mà không xóa dữ liệu cũ.

Phần 2 - Thực thi: Hoàn thiện file HibernateConfig.java
package com.pharmacy.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.datasource.DriverManagerDataSource;
import org.springframework.orm.hibernate5.HibernateTransactionManager;
import org.springframework.orm.hibernate5.LocalSessionFactoryBean;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.annotation.EnableTransactionManagement;

import javax.sql.DataSource;
import java.util.Properties;

@Configuration
@EnableTransactionManagement
public class HibernateConfig {

    @Bean
    public LocalSessionFactoryBean sessionFactory() {
        LocalSessionFactoryBean sessionFactory = new LocalSessionFactoryBean();
        sessionFactory.setDataSource(dataSource());
        // Quét các class Entity trong đúng package
        sessionFactory.setPackagesToScan("com.pharmacy.entity"); 

        Properties props = new Properties();
        
        // 1. Cấu hình Dialect (Bộ thông dịch cho MySQL)
        props.put("hibernate.dialect", "org.hibernate.dialect.MySQL8Dialect");
        
        // 2. Cấu hình Tự động tạo bảng (Nhiệm vụ chính của bài tập)
        props.put("hibernate.hbm2ddl.auto", "update");
        
        // 3. Hiển thị log SQL ra console để dễ debug
        props.put("hibernate.show_sql", "true");
        props.put("hibernate.format_sql", "true");

        sessionFactory.setHibernateProperties(props);
        return sessionFactory;
    }

    @Bean
    public DataSource dataSource() {
        DriverManagerDataSource dataSource = new DriverManagerDataSource();
        dataSource.setDriverClassName("com.mysql.cj.jdbc.Driver");
        dataSource.setUrl("jdbc:mysql://localhost:3306/pharmacy_db?useSSL=false&serverTimezone=UTC");
        dataSource.setUsername("root");
        dataSource.setPassword("your_password"); // Thay bằng pass của ní
        return dataSource;
    }

    @Bean
    public PlatformTransactionManager hibernateTransactionManager() {
        HibernateTransactionManager transactionManager = new HibernateTransactionManager();
        transactionManager.setSessionFactory(sessionFactory().getObject());
        return transactionManager;
    }
}