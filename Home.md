Welcome to the sry-dada wiki!
DB dumps

--
-- Create schema doctor_management
--

CREATE DATABASE IF NOT EXISTS doctor_management;
USE doctor_management;

--
-- Definition of table `doctor_detail`
--

DROP TABLE IF EXISTS `doctor_detail`;
CREATE TABLE `doctor_detail` (
  `doctor_id` int(11) NOT NULL auto_increment,
  `doctor_name` varchar(45) default NULL,
  `doctor_number` varchar(10) default NULL,
  `doctor_homeaddress` varchar(255) default NULL,
  `doctor_adhaar_number` varchar(20) default NULL,
  `doctor_highestdegree` varchar(20) default NULL,
  `doctor_expertized` varchar(30) default NULL,
  `is_doctor_govt_servant` varchar(4) default NULL,
  `onetime_consulting_fee` varchar(20) default NULL,
  `doctor_days_to_check_free_in_consulting_fee` int(5) default NULL,
  `doctor_shop_address` varchar(255) default NULL,
  PRIMARY KEY  (`doctor_id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `doctor_detail`
--
