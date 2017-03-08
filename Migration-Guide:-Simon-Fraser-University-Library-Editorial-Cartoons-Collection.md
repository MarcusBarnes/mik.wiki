> This page is under construction..

# Overview

This migration guide describes using MIK to migrate content from a locally developed, one-off database application to Islandora. The collection contained over 11,000 editorial cartoons collected by the Simon Fraser University Library over a period of about 15 years (and the collection is still growing).

The source platform for this migration was a locally developed database application that provided to user interfaces: one for end users to search and browse the collection, and another for adminstrative staff to add, edit, and delete records from the database. The migration involved:

1. extracting data from the source database
1. ensuring that the master TIFFs for the cartoons were organized such that MIK could access them
1. using MIK's CSV Single File toolchain to generate Islandora ingest packages.

## Step 1: extracting data from the source database

```sql
--
-- Table structure for table `Cartoonists`
--
CREATE TABLE `Cartoonists` (
  `CartoonistID` int(5) unsigned NOT NULL AUTO_INCREMENT,
  `Name` varchar(100) DEFAULT NULL,
  `LastUpdatedBy` varchar(10) DEFAULT NULL,
  `ModifiedOn` datetime NOT NULL DEFAULT '0000-00-00 00:00:00',
  PRIMARY KEY (`CartoonistID`)
)

--
-- Table structure for table `Cartoons`
--
CREATE TABLE `Cartoons` (
  `CartoonID` int(5) unsigned NOT NULL AUTO_INCREMENT,
  `CartoonKey` varchar(20) NOT NULL DEFAULT '',
  `CartoonistID` int(5) unsigned NOT NULL DEFAULT '0',
  `DateOnCartoon` date NOT NULL DEFAULT '0000-00-00',
  `CartoonText` text,
  `PhysicalDescription` text,
  `CitedIn` text,
  `ProcessingNotes` text,
  `ShowOnPublicPage` enum('Y','N') DEFAULT NULL,
  `LastUpdatedBy` varchar(10) DEFAULT NULL,
  `ModifiedOn` datetime NOT NULL DEFAULT '0000-00-00 00:00:00',
  `DisplayNotes` text,
  `PublicationInfo` text,
  `MsCCode` text,
  `ImageType` text,
  `ImageResolution` text,
  `Checksum` text,
  PRIMARY KEY (`CartoonID`)
);

--
-- Table structure for table `CartoonsPlusSubjects`
--
CREATE TABLE `CartoonsPlusSubjects` (
  `CartoonID` int(5) unsigned NOT NULL DEFAULT '0',
  `SubjectID` int(5) unsigned NOT NULL DEFAULT '0',
  PRIMARY KEY (`CartoonID`,`SubjectID`)
);

--
-- Table structure for table `SearchingData`
--
CREATE TABLE `SearchingData` (
  `CartoonID` int(5) unsigned NOT NULL DEFAULT '0',
  `CartoonKey` varchar(20) NOT NULL DEFAULT '',
  `CartoonistID` int(5) unsigned NOT NULL DEFAULT '0',
  `CartoonistName` varchar(50) NOT NULL DEFAULT '',
  `DateOnCartoon` varchar(15) NOT NULL DEFAULT '',
  `CartoonText` text NOT NULL,
  `DisplayNotes` text NOT NULL,
  `ShowOnPublicPage` enum('Y','N') DEFAULT NULL,
  `PublicationInfo` text,
  `McCCode` text,
  `Subjects` text NOT NULL,
  PRIMARY KEY (`CartoonID`),
  KEY `CartoonKey` (`CartoonKey`),
  KEY `CartoonistID` (`CartoonistID`),
  KEY `CartoonistName` (`CartoonistName`),
  KEY `DateOnCartoon` (`DateOnCartoon`)
);

--
-- Table structure for table `Subjects`
--
CREATE TABLE `Subjects` (
  `SubjectID` int(5) unsigned NOT NULL AUTO_INCREMENT,
  `Subject` varchar(255) NOT NULL DEFAULT '',
  `Source` varchar(30) DEFAULT NULL,
  `Notes` text,
  `LastUpdatedBy` varchar(10) DEFAULT NULL,
  `ModifiedOn` datetime NOT NULL DEFAULT '0000-00-00 00:00:00',
  `UseSubjectID` int(5) unsigned NOT NULL DEFAULT '0',
  PRIMARY KEY (`SubjectID`)
);
```

## Step 2: 1. ensuring that the master TIFFs for the cartoons were organized such that MIK could access them

Images were not stored in the db. Each cartoon record linked to a GIF version of the master TIFF.

## Step 3: 1. using MIK's CSV Single File toolchain to generate Islandora ingest packages

The mappings file..

