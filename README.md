# Lab_5
-- ЛР №5. Вариант 14. MySQL 8.0.16+; выполнять ОДИН РАЗ на сервере MySQL.
-- Создаётся отдельная учебная база hospital_lab5, исходная hospital_db не изменяется.
CREATE DATABASE hospital_lab5 CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
USE hospital_lab5;
SET NAMES utf8mb4;

CREATE TABLE Departments (
 department_id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
 name VARCHAR(100) NOT NULL UNIQUE,
 floor TINYINT UNSIGNED NOT NULL,
 phone VARCHAR(25) NOT NULL,
 CONSTRAINT ck_department_floor CHECK (floor BETWEEN 1 AND 20)
) ENGINE=InnoDB COMMENT='Отделения';

CREATE TABLE Specialties (
 specialty_id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
 name VARCHAR(100) NOT NULL UNIQUE
) ENGINE=InnoDB COMMENT='Специальности врачей';

CREATE TABLE Doctors (
 doctor_id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
 last_name VARCHAR(60) NOT NULL,
 first_name VARCHAR(60) NOT NULL,
 patronymic VARCHAR(60) NULL,
 specialty_id INT UNSIGNED NOT NULL,
 department_id INT UNSIGNED NOT NULL,
 phone VARCHAR(25) NOT NULL UNIQUE,
 CONSTRAINT fk_doctor_specialty FOREIGN KEY (specialty_id) REFERENCES Specialties(specialty_id) ON DELETE RESTRICT ON UPDATE RESTRICT,
 CONSTRAINT fk_doctor_department FOREIGN KEY (department_id) REFERENCES Departments(department_id) ON DELETE RESTRICT ON UPDATE RESTRICT,
 CONSTRAINT ck_doctor_name CHECK (CHAR_LENGTH(TRIM(last_name)) > 0 AND CHAR_LENGTH(TRIM(first_name)) > 0)
) ENGINE=InnoDB COMMENT='Врачи';

CREATE TABLE Wards (
 ward_id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
 department_id INT UNSIGNED NOT NULL,
 number VARCHAR(10) NOT NULL,
 capacity TINYINT UNSIGNED NOT NULL,
 UNIQUE KEY uq_ward_number (department_id, number),
 CONSTRAINT ck_ward_capacity CHECK (capacity BETWEEN 1 AND 8),
 CONSTRAINT fk_ward_department FOREIGN KEY (department_id) REFERENCES Departments(department_id) ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB COMMENT='Палаты';

CREATE TABLE Diseases (
 disease_id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
 icd_code VARCHAR(10) NOT NULL UNIQUE,
 name VARCHAR(150) NOT NULL UNIQUE
) ENGINE=InnoDB COMMENT='Основные диагнозы';

CREATE TABLE Patients (
 patient_id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
 last_name VARCHAR(60) NOT NULL,
 first_name VARCHAR(60) NOT NULL,
 patronymic VARCHAR(60) NULL,
 birth_date DATE NOT NULL,
 sex ENUM('М','Ж') NOT NULL,
 policy_number CHAR(16) NOT NULL UNIQUE,
 phone VARCHAR(25) NULL,
 address VARCHAR(250) NOT NULL,
 CONSTRAINT ck_patient_birth CHECK (birth_date >= '1900-01-01'),
 CONSTRAINT ck_patient_policy CHECK (policy_number REGEXP '^[0-9]{16}$'),
 CONSTRAINT ck_patient_name CHECK (CHAR_LENGTH(TRIM(last_name)) > 0 AND CHAR_LENGTH(TRIM(first_name)) > 0),
 INDEX ix_patient_name(last_name,first_name)
) ENGINE=InnoDB COMMENT='Пациенты; все учебные данные вымышлены';

CREATE TABLE Hospitalizations (
 hospitalization_id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
 patient_id INT UNSIGNED NOT NULL,
 doctor_id INT UNSIGNED NOT NULL,
 ward_id INT UNSIGNED NOT NULL,
 disease_id INT UNSIGNED NOT NULL,
 bed_number TINYINT UNSIGNED NOT NULL,
 admission_date DATE NOT NULL,
 discharge_date DATE NULL,
 notes VARCHAR(500) NULL,
 active_patient_id INT UNSIGNED GENERATED ALWAYS AS (IF(discharge_date IS NULL, patient_id, NULL)) STORED,
 UNIQUE KEY uq_one_active_stay(active_patient_id),
 CONSTRAINT ck_stay_dates CHECK (discharge_date IS NULL OR discharge_date >= admission_date),
 CONSTRAINT ck_stay_bed CHECK (bed_number BETWEEN 1 AND 8),
 CONSTRAINT fk_stay_patient FOREIGN KEY (patient_id) REFERENCES Patients(patient_id) ON DELETE RESTRICT ON UPDATE RESTRICT,
 CONSTRAINT fk_stay_doctor FOREIGN KEY (doctor_id) REFERENCES Doctors(doctor_id) ON DELETE RESTRICT ON UPDATE RESTRICT,
 CONSTRAINT fk_stay_ward FOREIGN KEY (ward_id) REFERENCES Wards(ward_id) ON DELETE RESTRICT ON UPDATE RESTRICT,
 CONSTRAINT fk_stay_disease FOREIGN KEY (disease_id) REFERENCES Diseases(disease_id) ON DELETE RESTRICT ON UPDATE RESTRICT,
 INDEX ix_stay_patient_dates(patient_id,admission_date,discharge_date),
 INDEX ix_stay_ward_bed_dates(ward_id,bed_number,admission_date,discharge_date),
 INDEX ix_stay_discharge(discharge_date)
) ENGINE=InnoDB COMMENT='Одна госпитализация, один основной диагноз, одна палата и лечащий врач';

-- 3. ALTER TABLE: добавление индекса для поиска госпитализаций по дате поступления.
ALTER TABLE Hospitalizations ADD INDEX ix_stay_admission_date (admission_date);

-- 4. INSERT INTO: ввод вымышленных демонстрационных данных во все 7 таблиц.
-- Все персональные сведения вымышлены. Сформировано: 2026-10-19

-- Выполнять только на пустых таблицах после database.sql.

USE hospital_lab5;

SET NAMES utf8mb4;

START TRANSACTION;

INSERT INTO Departments (department_id,name,floor,phone) VALUES
(1,'Терапевтическое',1,'+7 (343) 555-01-01'),
(2,'Кардиологическое',2,'+7 (343) 555-01-02'),
(3,'Неврологическое',3,'+7 (343) 555-01-03'),
(4,'Хирургическое',4,'+7 (343) 555-01-04'),
(5,'Пульмонологическое',5,'+7 (343) 555-01-05');

INSERT INTO Specialties (specialty_id,name) VALUES
(1,'Терапевт'),
(2,'Кардиолог'),
(3,'Невролог'),
(4,'Хирург'),
(5,'Пульмонолог');

INSERT INTO Doctors (doctor_id,last_name,first_name,patronymic,specialty_id,department_id,phone) VALUES
(1,'Соколова','Елена','Андреевна',1,1,'+7 (900) 000-10-01'),
(2,'Морозов','Дмитрий','Игоревич',1,1,'+7 (900) 000-10-02'),
(3,'Кузнецова','Анна','Сергеевна',2,2,'+7 (900) 000-10-03'),
(4,'Попов','Алексей','Викторович',2,2,'+7 (900) 000-10-04'),
(5,'Волкова','Мария','Павловна',3,3,'+7 (900) 000-10-05'),
(6,'Орлов','Сергей','Николаевич',3,3,'+7 (900) 000-10-06'),
(7,'Лебедев','Иван','Александрович',4,4,'+7 (900) 000-10-07'),
(8,'Новикова','Ольга','Михайловна',5,5,'+7 (900) 000-10-08');

INSERT INTO Wards (ward_id,department_id,number,capacity) VALUES
(1,1,'101',4),
(2,1,'102',2),
(3,2,'201',4),
(4,2,'202',2),
(5,3,'301',4),
(6,3,'302',2),
(7,4,'401',4),
(8,4,'402',2),
(9,5,'501',4),
(10,5,'502',2);

INSERT INTO Diseases (disease_id,icd_code,name) VALUES
(1,'K29.5','Хронический гастрит'),
(2,'E11.9','Сахарный диабет 2 типа'),
(3,'I10','Артериальная гипертензия'),
(4,'I20.9','Стенокардия'),
(5,'G43.9','Мигрень'),
(6,'M54.1','Радикулопатия'),
(7,'K35.8','Острый аппендицит'),
(8,'K80.2','Желчнокаменная болезнь'),
(9,'J18.9','Внебольничная пневмония'),
(10,'J45.9','Бронхиальная астма');

INSERT INTO Patients (patient_id,last_name,first_name,patronymic,birth_date,sex,policy_number,phone,address) VALUES
(1,'Иванов','Андрей','Сергеевич','1968-02-02','М','9900000000000001','+7 (900) 100-00-01','г. Учебный, ул. Примерная, д. 1, кв. 11'),
(2,'Петрова','Наталья','Игоревна','1975-03-03','Ж','9900000000000002','+7 (900) 100-00-02','г. Учебный, ул. Примерная, д. 2, кв. 12'),
(3,'Смирнов','Михаил','Олегович','1982-04-04','М','9900000000000003','+7 (900) 100-00-03','г. Учебный, ул. Примерная, д. 3, кв. 13'),
(4,'Козлова','Татьяна','Павловна','1989-05-05','Ж','9900000000000004','+7 (900) 100-00-04','г. Учебный, ул. Примерная, д. 4, кв. 14'),
(5,'Васильев','Роман','Алексеевич','1996-06-06','М','9900000000000005','+7 (900) 100-00-05','г. Учебный, ул. Примерная, д. 5, кв. 15'),
(6,'Николаева','Ирина','Викторовна','1961-07-07','Ж','9900000000000006','+7 (900) 100-00-06','г. Учебный, ул. Примерная, д. 6, кв. 16'),
(7,'Фёдоров','Павел','Андреевич','1968-08-08','М','9900000000000007','+7 (900) 100-00-07','г. Учебный, ул. Примерная, д. 7, кв. 17'),
(8,'Егорова','Светлана','Дмитриевна','1975-09-09','Ж','9900000000000008','+7 (900) 100-00-08','г. Учебный, ул. Примерная, д. 8, кв. 18'),
(9,'Михайлов','Денис','Николаевич','1982-10-10','М','9900000000000009','+7 (900) 100-00-09','г. Учебный, ул. Примерная, д. 9, кв. 19'),
(10,'Павлова','Людмила','Сергеевна','1989-11-11','Ж','9900000000000010','+7 (900) 100-00-10','г. Учебный, ул. Примерная, д. 10, кв. 20'),
(11,'Алексеев','Владимир','Ильич','1996-12-12','М','9900000000000011','+7 (900) 100-00-11','г. Учебный, ул. Примерная, д. 11, кв. 21'),
(12,'Семёнова','Вера','Анатольевна','1961-01-13','Ж','9900000000000012','+7 (900) 100-00-12','г. Учебный, ул. Примерная, д. 12, кв. 22'),
(13,'Степанов','Кирилл','Романович','1968-02-14','М','9900000000000013','+7 (900) 100-00-13','г. Учебный, ул. Примерная, д. 13, кв. 23'),
(14,'Зайцева','Екатерина','Борисовна','1975-03-15','Ж','9900000000000014','+7 (900) 100-00-14','г. Учебный, ул. Примерная, д. 14, кв. 24'),
(15,'Борисов','Виктор','Петрович','1982-04-16','М','9900000000000015','+7 (900) 100-00-15','г. Учебный, ул. Примерная, д. 15, кв. 25'),
(16,'Яковлева','Алёна','Олеговна','1989-05-17','Ж','9900000000000016','+7 (900) 100-00-16','г. Учебный, ул. Примерная, д. 16, кв. 26'),
(17,'Григорьев','Никита','Михайлович','1996-06-18','М','9900000000000017','+7 (900) 100-00-17','г. Учебный, ул. Примерная, д. 17, кв. 27'),
(18,'Романова','Дарья','Ивановна','1961-07-19','Ж','9900000000000018','+7 (900) 100-00-18','г. Учебный, ул. Примерная, д. 18, кв. 28'),
(19,'Белов','Артур','Валерьевич','1968-08-20','М','9900000000000019','+7 (900) 100-00-19','г. Учебный, ул. Примерная, д. 19, кв. 29'),
(20,'Тарасова','Оксана','Юрьевна','1975-09-21','Ж','9900000000000020','+7 (900) 100-00-20','г. Учебный, ул. Примерная, д. 20, кв. 30');

INSERT INTO Hospitalizations (hospitalization_id,patient_id,doctor_id,ward_id,disease_id,bed_number,admission_date,discharge_date,notes) VALUES
(1,1,1,1,1,1,'2026-04-02','2026-04-05','Плановое лечение; состояние улучшилось'),
(2,2,4,3,4,1,'2026-04-07','2026-04-11','Плановое лечение; состояние улучшилось'),
(3,3,5,5,5,1,'2026-04-12','2026-04-17','Плановое лечение; состояние улучшилось'),
(4,4,7,7,8,1,'2026-04-17','2026-04-23','Плановое лечение; состояние улучшилось'),
(5,5,8,9,9,1,'2026-04-22','2026-04-29','Плановое лечение; состояние улучшилось'),
(6,6,2,2,2,2,'2026-04-27','2026-05-05','Плановое лечение; состояние улучшилось'),
(7,7,3,4,3,2,'2026-05-02','2026-05-11','Плановое лечение; состояние улучшилось'),
(8,8,6,6,6,2,'2026-05-07','2026-05-17','Плановое лечение; состояние улучшилось'),
(9,9,7,8,7,2,'2026-05-12','2026-05-23','Плановое лечение; состояние улучшилось'),
(10,10,8,10,10,2,'2026-05-17','2026-05-20','Плановое лечение; состояние улучшилось'),
(11,11,1,1,1,1,'2026-05-22','2026-05-26','Плановое лечение; состояние улучшилось'),
(12,12,4,3,4,1,'2026-05-27','2026-06-01','Плановое лечение; состояние улучшилось'),
(13,13,5,5,5,1,'2026-06-01','2026-06-07','Плановое лечение; состояние улучшилось'),
(14,14,7,7,8,1,'2026-06-06','2026-06-13','Плановое лечение; состояние улучшилось'),
(15,15,8,9,9,1,'2026-06-11','2026-06-19','Плановое лечение; состояние улучшилось'),
(16,16,2,2,2,2,'2026-06-16','2026-06-25','Плановое лечение; состояние улучшилось'),
(17,17,3,4,3,2,'2026-06-21','2026-07-01','Плановое лечение; состояние улучшилось'),
(18,18,6,6,6,2,'2026-06-26','2026-07-07','Плановое лечение; состояние улучшилось'),
(19,19,7,8,7,2,'2026-07-01','2026-07-04','Плановое лечение; состояние улучшилось'),
(20,20,8,10,10,2,'2026-07-06','2026-07-10','Плановое лечение; состояние улучшилось'),
(21,1,1,1,1,1,'2026-07-11','2026-07-16','Плановое лечение; состояние улучшилось'),
(22,2,4,3,4,1,'2026-07-16','2026-07-22','Плановое лечение; состояние улучшилось'),
(23,3,5,5,5,1,'2026-07-21','2026-07-28','Плановое лечение; состояние улучшилось'),
(24,4,7,7,8,1,'2026-07-26','2026-08-03','Плановое лечение; состояние улучшилось'),
(25,5,8,9,9,1,'2026-07-31','2026-08-09','Плановое лечение; состояние улучшилось'),
(26,11,1,1,1,1,'2026-10-17',NULL,'Продолжает лечение'),
(27,12,4,3,4,1,'2026-10-16',NULL,'Продолжает лечение'),
(28,13,5,5,5,1,'2026-10-15',NULL,'Продолжает лечение'),
(29,14,7,7,8,1,'2026-10-14',NULL,'Продолжает лечение'),
(30,15,8,9,9,1,'2026-10-13',NULL,'Продолжает лечение'),
(31,16,2,2,2,1,'2026-10-12',NULL,'Продолжает лечение'),
(32,17,3,4,3,1,'2026-10-11',NULL,'Продолжает лечение'),
(33,18,6,6,6,1,'2026-10-10',NULL,'Продолжает лечение'),
(34,19,7,8,7,1,'2026-10-09',NULL,'Продолжает лечение'),
(35,20,8,10,10,1,'2026-10-08',NULL,'Продолжает лечение');

COMMIT;

-- 5. INSERT / UPDATE / DELETE: проверка изменения и удаления отдельной записи.
-- Создаём тестового пациента без госпитализаций, чтобы не нарушить внешние ключи.
INSERT INTO Patients (last_name, first_name, patronymic, birth_date, sex,
                      policy_number, phone, address)
VALUES ('Проверочный', 'Пациент', NULL, '1995-01-12', 'М',
        '9900000000009999', '+7 (900) 111-11-11', 'Учебный адрес');
SET @test_patient_id = LAST_INSERT_ID();
UPDATE Patients
SET phone = '+7 (900) 222-22-22'
WHERE patient_id = @test_patient_id;
DELETE FROM Patients
WHERE patient_id = @test_patient_id;

-- 6. CREATE USER / GRANT: роли из анализа требований (ЛР №1).
-- Выполнять под администратором MySQL с правами CREATE USER и GRANT.
-- MySQL генерирует случайные пароли и показывает их при создании пользователей.
-- Аккаунты ограничены подключением с localhost.
CREATE USER IF NOT EXISTS 'hospital_registrar'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
CREATE USER IF NOT EXISTS 'hospital_doctor'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
CREATE USER IF NOT EXISTS 'hospital_nurse'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
CREATE USER IF NOT EXISTS 'hospital_head'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
CREATE USER IF NOT EXISTS 'hospital_reference_admin'@'localhost' IDENTIFIED BY RANDOM PASSWORD;
CREATE USER IF NOT EXISTS 'hospital_analyst'@'localhost' IDENTIFIED BY RANDOM PASSWORD;

-- Регистратор: оформление приёма и выписки, просмотр справочников.
GRANT SELECT, INSERT, UPDATE ON hospital_lab5.Patients TO 'hospital_registrar'@'localhost';
GRANT SELECT, INSERT, UPDATE ON hospital_lab5.Hospitalizations TO 'hospital_registrar'@'localhost';
GRANT SELECT ON hospital_lab5.Doctors TO 'hospital_registrar'@'localhost';
GRANT SELECT ON hospital_lab5.Departments TO 'hospital_registrar'@'localhost';
GRANT SELECT ON hospital_lab5.Wards TO 'hospital_registrar'@'localhost';
GRANT SELECT ON hospital_lab5.Diseases TO 'hospital_registrar'@'localhost';

-- Лечащий врач: просмотр пациентов, диагнозов и корректировка госпитализаций.
GRANT SELECT, UPDATE ON hospital_lab5.Hospitalizations TO 'hospital_doctor'@'localhost';
GRANT SELECT ON hospital_lab5.Patients TO 'hospital_doctor'@'localhost';
GRANT SELECT ON hospital_lab5.Diseases TO 'hospital_doctor'@'localhost';
GRANT SELECT ON hospital_lab5.Wards TO 'hospital_doctor'@'localhost';

-- Старшая медсестра: контроль размещения пациентов и вместимости палат.
GRANT SELECT ON hospital_lab5.Wards TO 'hospital_nurse'@'localhost';
GRANT SELECT ON hospital_lab5.Hospitalizations TO 'hospital_nurse'@'localhost';
GRANT SELECT ON hospital_lab5.Departments TO 'hospital_nurse'@'localhost';

-- Заведующий отделением: просмотр данных и контроль нагрузки.
GRANT SELECT ON hospital_lab5.Patients TO 'hospital_head'@'localhost';
GRANT SELECT ON hospital_lab5.Hospitalizations TO 'hospital_head'@'localhost';
GRANT SELECT ON hospital_lab5.Doctors TO 'hospital_head'@'localhost';
GRANT SELECT ON hospital_lab5.Wards TO 'hospital_head'@'localhost';
GRANT SELECT ON hospital_lab5.Departments TO 'hospital_head'@'localhost';

-- Администратор справочников: поддержка справочной информации.
GRANT SELECT, INSERT, UPDATE ON hospital_lab5.Departments TO 'hospital_reference_admin'@'localhost';
GRANT SELECT, INSERT, UPDATE ON hospital_lab5.Specialties TO 'hospital_reference_admin'@'localhost';
GRANT SELECT, INSERT, UPDATE ON hospital_lab5.Doctors TO 'hospital_reference_admin'@'localhost';
GRANT SELECT, INSERT, UPDATE ON hospital_lab5.Wards TO 'hospital_reference_admin'@'localhost';
GRANT SELECT, INSERT, UPDATE ON hospital_lab5.Diseases TO 'hospital_reference_admin'@'localhost';

-- Аналитик: доступ к обезличенным данным о госпитализациях и справочникам.
GRANT SELECT ON hospital_lab5.Hospitalizations TO 'hospital_analyst'@'localhost';
GRANT SELECT ON hospital_lab5.Doctors TO 'hospital_analyst'@'localhost';
GRANT SELECT ON hospital_lab5.Departments TO 'hospital_analyst'@'localhost';
GRANT SELECT ON hospital_lab5.Wards TO 'hospital_analyst'@'localhost';
GRANT SELECT ON hospital_lab5.Diseases TO 'hospital_analyst'@'localhost';
-- У аналитика нет доступа к Patients: адресам, телефонам и полисам.
-- Права ограничиваются таблицами; разделение по конкретному врачу и отделению
-- в данной учебной модели на уровне отдельных строк не реализовано.

-- 7. DESCRIBE: метаданные всех 7 таблиц.
DESCRIBE Departments;
DESCRIBE Specialties;
DESCRIBE Doctors;
DESCRIBE Wards;
DESCRIBE Diseases;
DESCRIBE Patients;
DESCRIBE Hospitalizations;
