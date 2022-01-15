Welcome to the carFinder wiki!
 here is the database schema 

-- Adminer 4.7.6 MySQL dump

SET NAMES utf8;
SET time_zone = '+00:00';
SET foreign_key_checks = 0;
SET sql_mode = 'NO_AUTO_VALUE_ON_ZERO';

SET NAMES utf8mb4;

DROP TABLE IF EXISTS `brand`;
CREATE TABLE `brand` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(100) NOT NULL,
  `url_us` varchar(400) NOT NULL,
  `url_ridc` varchar(400) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


DROP TABLE IF EXISTS `gen_ridc`;
CREATE TABLE `gen_ridc` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `full_name` varchar(60) NOT NULL,
  `name` varchar(60) NOT NULL,
  `url` varchar(400) NOT NULL,
  `model_id` int(11) NOT NULL,
  `year` varchar(10) NOT NULL,
  `b_l_f` int(11) NOT NULL,
  `b_l` int(11) NOT NULL,
  `b_w` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `model_id` (`model_id`),
  CONSTRAINT `gen_ridc_ibfk_1` FOREIGN KEY (`model_id`) REFERENCES `model` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


DROP TABLE IF EXISTS `model`;
CREATE TABLE `model` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(60) NOT NULL,
  `brand` int(11) NOT NULL,
  `url_us` varchar(400) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `brand` (`brand`),
  CONSTRAINT `model_ibfk_1` FOREIGN KEY (`brand`) REFERENCES `brand` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


DROP VIEW IF EXISTS `model_brand`;
CREATE TABLE `model_brand` (`m_id` int(11), `b_id` int(11), `brand_name` varchar(100), `model_url_us` varchar(400), `model_name` varchar(60));


DROP VIEW IF EXISTS `model_ridc`;
CREATE TABLE `model_ridc` (`m_id` int(11), `brand_name` varchar(100), `model_name` varchar(60), `ridc_name` varchar(60), `year` varchar(10), `b_l_f` int(11), `b_l` int(11), `b_w` int(11), `url` varchar(400));


DROP TABLE IF EXISTS `model_brand`;
CREATE ALGORITHM=UNDEFINED SQL SECURITY DEFINER VIEW `model_brand` AS select `m`.`id` AS `m_id`,`b`.`id` AS `b_id`,`b`.`name` AS `brand_name`,`m`.`url_us` AS `model_url_us`,`m`.`name` AS `model_name` from (`model` `m` join `brand` `b` on(`m`.`brand` = `b`.`id`));

DROP TABLE IF EXISTS `model_ridc`;
CREATE ALGORITHM=UNDEFINED SQL SECURITY DEFINER VIEW `model_ridc` AS select `mb`.`m_id` AS `m_id`,`mb`.`brand_name` AS `brand_name`,`mb`.`model_name` AS `model_name`,`g`.`full_name` AS `ridc_name`,`g`.`year` AS `year`,`g`.`b_l_f` AS `b_l_f`,`g`.`b_l` AS `b_l`,`g`.`b_w` AS `b_w`,`g`.`url` AS `url` from (`model_brand` `mb` join `gen_ridc` `g` on(`mb`.`m_id` = `g`.`model_id`));

-- 2022-01-15 08:05:24
