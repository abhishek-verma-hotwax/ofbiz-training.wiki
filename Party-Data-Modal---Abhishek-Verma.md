## **Party Data modal Assignment**

When I started to study the party data model, it was confusing that so many entities were connected and shared relationships like one-to-one, one-to-many, many-to-many, and many-to-one. But in the data modal, I have seen I patten to identify entities that are main in the data modal like suffix and prefixes in the names of the entities there is one common prefix which is using in most of the table of party data modal is **Party** keyword there are many entities which have direct and indirect connections with **Party** the main **key** entity this entity shares **partyId** which is unique and shared through whole data modal to identify and party unique in whole system.

### Here we have a sample JSON data for inserting according to the data modal.

```JSON
{
	"firstName":"Abhishek",
	"lastName":"Verma",
	"mobileNo":"9998887776",
	"gender":"M",
	"height":"5.9",
	"weight":"82",
	"email":"abhishek.verma@hotwaxsystems.com"
	"address":[
		{
			"firstName":"Abhishek"
			"lastName":"Verma",
			"houseNo":"110",
			"streetAddress":null,
			"area":"Rajendra Nagar",
			"city":"Indore",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"452012",
			"addressType":"Home"
		},
		{
			"name":"P.M.B. Gujrati Science College"
			"houseNo":"1",
			"streetAddress":"Nasiya Rd, Luniyapura",
			"area":"Chhoti Gwaltoli",
			"city":"Indore",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"452001",
			"addressType":"UG College"
		},
		{
			"name":"Medicaps University"
			"houseNo":null,
			"streetAddress":"AB Rd, Pigdamber",
			"area":"Rau",
			"city":"Indore",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"453331",
			"addressType":"PG College"
		},
		{
			"name":"Hotwax Systems"
			"houseNo":"80",
			"streetAddress":"Scheme Number 78",
			"area":"Part II, Vijay Nagar",
			"city":"Indore",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"452010",
			"addressType":"Office"
		}
	]
}
```
### Data Insertion
Now, we have our sample JSON data then we are inserting this data into systems using queries 

1. First we insert record into the master entity query to get the **partyId**
```SQL
insert into party (party_id,party_type_id,status_id) values ('3000','PERSON','PARTY_ENABLED')
```

> Person entity has the foreign key relationship with the party as its parent entity so each time when we add a new person we always have to create a new party. (it has many-to-one relation ship with the **Party** entity)

2. Secondly we create the person using the **partyId** 
```SQL
(party_id,first_name,last_name,personal_title,gender,birth_date,height,weight) values ('3000','Abhishek','Verma','Mr.','M','1997-07-23',5.9,83)
```

3. Then we add the contact information of the person
```SQL
insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('3000','EMAIL_ADDRESS','abhishek.verma@hotwaxsystems.com')

insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('3001','TELECOM_NUMBER',null)
insert into telecom_number (contact_mech_id,country_code,contact_number) values ('3001','91',9998887776)

insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('3002','POSTAL_ADDRESS',null)
insert into postal_address (contact_mech_id,to_name,attn_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('3002','abhishek verma',’Home’,'Parashar Nagar','Rajendra Nagar',44,'Indore','452012','IND','IN-MP')
insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('3000','3002','2000-01-02 01:00:01')

insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('3003','POSTAL_ADDRESS',null)
insert into postal_address (contact_mech_id,to_name,attn_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('3003','P.M.B. Gujrati Science College','UG College','Nasiya Rd, Luniyapura','Chhoti Gwaltoli',1,'Indore','452001','IND','IN-MP')
insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('3000','3003','2000-01-02 01:00:02')

insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('3004','POSTAL_ADDRESS',null)
insert into postal_address (contact_mech_id,to_name,attn_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('3004','Medicaps University','PG College','AB Rd, Pigdamber','rau',null,'Indore','453331','IND','IN-MP')
insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('3000','3004','2000-01-01 00:00:04')

insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('3005','POSTAL_ADDRESS',null)
insert into postal_address (contact_mech_id,to_name,attn_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('3005','Hotwax Systems','Office','Scheme Number 78','Part II, Vijay Nagar',80,'Indore','452010','IND','IN-MP')
insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('3000','3005','2000-01-01 00:00:05')
```

