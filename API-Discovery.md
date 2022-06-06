Patient information can be found using the following.  Assuming the default username and password.

`curl -i -X get 'http://10.0.0.110/api/v1/patient/search?term=Charles' -H 'content-type=text/xml' -H 'Authorization: Basic YWRtaW46YWRtaW4='`

Update patient information with PASAPI

`curl -i -X put 'http://10.0.0.110/PASAPI/V1/Patient/6' -H 'Accept: application/xml' -H 'X-OE-Partial-Record: 1' -H 'Authorization: Basic YWRtaW46YWRtaW4=' -d '@patient-test.xml'`