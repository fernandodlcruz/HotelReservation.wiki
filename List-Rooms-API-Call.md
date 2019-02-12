**URL:** 
http://localhost:8080/HotelReservation/listrooms

**Method:**
POST

**Header:** 
_Content-Type:_ application/json

**Body:**
{
  "roomNumber": 0, 
  "checkInDate": "2019-02-16T00:00:00", 
  "checkOutDate": "2019-02-18T00:00:00",
  "roomCapacity": 3
}

**Body explanation:**

roomNumber -> should be zero
Date fields -> yyyy-MM-ddThh:mm:ss
roomCapacity -> number of guests