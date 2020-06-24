

# changes to rms-campus-service & rms-employee-service:
```
   - Endpoints to access the history of campuses, buildings, rooms, etc.
      - [GET] getCampusHistory(int campusId)
      - [GET] getBuildingHistory(int buildingId)
      - [GET] getRoomHistory(int buildingID)
   - Get user/employee history
      - [GET] getUserHistory(int userId)
      - [GET] getEmployeeHistory(int employeeId)
         - (note these two are different)
   - Post/Update/Delete requests
      - Endpoints should be available for post/update/delete for campus 
        & employee services, we just didn't have the time to implement them
        on the UI side
   - [UI] Post is very close, all that really needs to be done is to hit
     the endpoint from the UI to the API, but there will be a lot of
     bug fixing to go with that.
   - [UI] Update/Delete aren't implemented, but material tables allows for
     some good ways to implement that. 
```
# Things that were outside the scope of our sprint:
```
   - batch service - (Sprint 2 Recommends to make this addition first as 
                      trainers do not have much data at the moment)
                   - [GET] getBatchByTrainerID
   - work order service
   - mail service
```