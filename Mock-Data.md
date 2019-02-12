**Room Data:**
INSERT INTO ROOM(RoomNumber, Capacity, Price, Description) 
	VALUES(1, 4, 100, 'Room with beach view'); 
INSERT INTO ROOM(RoomNumber, Capacity,Price,Description) 
	VALUES(2, 4, 75, 'Room with partial view of the beach'); 
INSERT INTO ROOM(RoomNumber, Capacity,Price,Description) 
	VALUES(3, 4, 50, 'Room with no view'); 
INSERT INTO ROOM(RoomNumber, Capacity,Price,Description) 
	VALUES(4, 3, 200, 'Room with beach and mountain view'); 
INSERT INTO ROOM(RoomNumber, Capacity,Price,Description) 
	VALUES(5, 3, 300, 'Room with beach and mountain view. Also beside the pool'); 
INSERT INTO ROOM(RoomNumber, Capacity,Price,Description) 
	VALUES(6, 3, 400, 'Room with beach and mountain view. Also beside the pool and the restaurant');

**Vendor Data:**
INSERT INTO VENDOR (Name, VendorToken)
	VALUES('Trivago', 'trivagoToken');
INSERT INTO VENDOR (Name, VendorToken)
	VALUES('Booking', 'bookingToken');

**Customer Data:**
INSERT INTO CUSTOMER (FirstName, LastName, Email, Phone, VendorID)
	VALUES('Fernando', 'de la Cruz', 'fernando.curz@email.com', 2369949777, 2);
INSERT INTO CUSTOMER (FirstName, LastName, Email, Phone, VendorID)
	VALUES('Rafael', 'R', 'rafael.r@email.com', 7788148501, 2);
INSERT INTO CUSTOMER (FirstName, LastName, Email, Phone, VendorID)
	VALUES('Samuel', 'Navarro', 'samuel.navarro@email.com', 7788731993, 1);
INSERT INTO CUSTOMER (FirstName, LastName, Email, Phone, VendorID)
	VALUES('John', 'Wick', 'john.wick@email.com', 6048764545, 1);

**Booking Data:**
INSERT INTO ROOM_BOOKING (RoomNumber, CustomerID, StartDate, EndDate)
	VALUES(1, 2, '2019-01-04', '2019-01-09');
INSERT INTO ROOM_BOOKING (RoomNumber, CustomerID, StartDate, EndDate)
	VALUES(2, 1, '2019-01-04', '2019-01-06');
INSERT INTO ROOM_BOOKING (RoomNumber, CustomerID, StartDate, EndDate)
	VALUES(6, 3, '2019-02-19', '2019-02-21');
INSERT INTO ROOM_BOOKING (RoomNumber, CustomerID, StartDate, EndDate)
	VALUES(5, 4, '2019-01-04', '2019-01-09');