# Data Mapping
| **LAAC field (type)**              | **Example value**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | **Mapped to (type)**                                                                                                                                                                                                                                                                                                                                     |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Organization Name (string) | Organization Name | Organization.name (string)<br>Service.name + " - Service" (string)<br>Location.name + " - Location" (string) |
| Contact Name (string) | John Smith | Contact.name (string) |
| Phone (string) | (123) 123 - 4444 | Phone.number (string) |
| Authored by (string) | Anonymous | **ignored** |
| Authored on (string) | Mon, 01/21/2019 - 12:08 | Parsed with "EEE, MM/dd/yyyy - HH:mm" format to Organization.yearIncorporated (LocalData) |
| Address (string) | City, State  12341<br>County<br><br>Address<br>City, State 12342<br>Country<br><br>Address<br>Attention<br>City, State 12342<br>Country | PhysycalAddress (details below) |
| Areas Served (string) | Area10, Area11, Area12, Area13 | Location.description (string) |
| Description of Service Types (string) | Descrprion of service types | Service.description (string) |
| Eligibility (string) | Description of eligibility             | Eligibility.eligibility (string) |
| Intake method (string) | Intake method | **ignored** |
| Legal Clinic Calendar URL (string) |  | **ignored** |
| Legal Help Category (string) |  | **ignored** |
| Legal Issues (string) |  | **ignored** |
| Offers Legal Representation | Yes/No | **ignored** |
| Organization Type (string) | Type | **ignored** |
| Service Types (string) | Service type 1, Service type 2 | Service.type (string) |
| Spoken Languages | Russian / Росси́я, Spanish / Español | Each language separated by ',' is saved as distinct Language entity (with value mapped to Language.language) |
| Website (string) | www.org.com | Organization.url (string) |
| Who We Are (string) | Who we are | Organzation.description (string) |
| ID | b25571c6-f547-4ecf-ab3f-7890474b8a92 | Service.externalDbId (string)<br>Location.externalDbId (string)<br>Organization.externalDbId (string)<br>Contact.externalDbId (string)<br>ServiceAtLocation.externalDbId (string)<br> |

# Physical Address Mapping
PhysicallAddress entity can be mapped using below patterns. They must be delivered in one of those three forms.

| **Supported address pattern**              | **Result entity**                                                                                                                                                                                                                                                                                                                                     |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| City, State  12341<br>Country | city = "City"<br>stateProvince = "State"<br>postalCode = "12341"<br>country = "Country"<br>address1 = "N/A"<br>attention = null |
| Address<br>City, State 12342<br>Country | city = "City"<br>stateProvince = "State"<br>postalCode = "12341"<br>country = "Country"<br>address1 = "Address"<br>attention = null |
| Address<br>Attention<br>City, State 12342<br>Country | city = "City"<br>stateProvince = "State"<br>postalCode = "12341"<br>country = "Country"<br>address1 = "Address"<br>attention = "Attention" |

# Restrictions
A parsed data should respect all restrictions described below. If a part of the data does not apply to these rules, it should not be persisted. 
<br>
<br>

| **Field** | **Restrictions** |
|-----------|------------------|
|Organization Name|not blank|
|Eligibility|not blank|
|Address|not blank|
|Contact Name|not blank|
|Spoken Languages|not blank|
|Phone|not blank|

# Entitites relatonships
* Organization is related to Locaton and Service
* Each Language is related to Service and Location
* Physical Address is related to Location
* Each Phone is related to Service and Location
* Service At Location is related to Serive and Location
* Eigibility is related to Service