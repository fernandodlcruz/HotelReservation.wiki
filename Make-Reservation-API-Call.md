**URL:**
http://localhost:8080/HotelReservation/booking/make-reservation

**Method:**
POST

**Header:**
Content-Type: application/json

**Body:**
{ 
  "bookingID": 0,  
  "room": { "roomNumber": 0, "roomCapacity": 0, "price": 0, "description": "" }, 
  "customer": { "id": 0, "firstName": "", "lastName": "", "email": "", "phone": "", "vendorID": 0 },  
  "startDate": "2019-02-16T00:00:00", 
  "endDate": "2019-02-18T00:00:00"
}

**Body explanation:**

bookingID -> should be zero
room: roomNumber -> required
customer: id -> required
Date fields -> yyyy-MM-ddThh:mm:ss