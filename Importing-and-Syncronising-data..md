# Initial Data imports.

## Patient information.
We the following information will be needed in a processable format, for example **CSV**, JSON, XML files.
1. Patient ID, a Unique identifier for the patient.
1. NHS Number, The partient's NHS number.
1. Hospital Number, the number for the hospital where the patient is registered.
1. Title, Mr, Mrs, Miss...
1. First Name
1. Surname
1. Date Of Birth, 1978-03-01
1. Gender M or F
1. Address Line 1
1. Address Line 2
1. City
1. County
1. Postcode
1. GB
1. Address type, typically, HOME
1. TelephoneNumber
1. Ethnic Group
1. Date Of Death
1. Practice Code, Identifier for the GP practice
1. Gp Code, Identifier for the GP.

Existing patient notes should be converted to images or PDF files and stored as follows.
* Each patient should have a sub-directory with their patient ID as the name of the directory.
* a text file "HEADER.txt" containing the name, address, patient id and telephone number, for each patient in each directory.
* Each not should be named as follows, yyyy-mm-dd-<SHORT-DESCRIPTION>.<EXT> 


## Appointment Data
1. Patient Id
1. Appointment Date, yyyy-mm-dd
1. Appointment Time, hh-mm
1. Appointment type, 
1. To see, who is the appointment with.

