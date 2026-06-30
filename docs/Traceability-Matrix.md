# Requirements Traceability Matrix (RTM)

This matrix maps requirements to their corresponding test cases across all three projects,
ensuring complete coverage and traceability from requirement to verification.

**Legend:** `HM-` = Handman, `ATH-` = Africa Travel Hub, `WNY-` = Wanyumba

| Requirement ID | Requirement | Module | Test Case IDs | Status |
|----------------|-------------|--------|---------------|--------|
| REQ-HM-01 | Users can register with email and password | User Authentication | HM-FUNC-001, HM-FUNC-002 | Pass |
| REQ-HM-02 | Users can log in and log out securely | User Authentication | HM-FUNC-003, HM-FUNC-004 | Pass |
| REQ-HM-03 | Customers can search for service providers | Service Search | HM-FUNC-010, HM-FUNC-011 | Pass |
| REQ-HM-04 | Customers can book a service and select a time slot | Booking | HM-FUNC-020, HM-FUNC-021 | Fail |
| REQ-HM-05 | Customers can pay for a booking | Payments | HM-FUNC-030, HM-FUNC-031 | Blocked |
| REQ-ATH-01 | Users can search for flights by route and date | Flight Search | ATH-FUNC-001, ATH-FUNC-002 | Pass |
| REQ-ATH-02 | Users can search and filter hotels | Hotel Search | ATH-FUNC-010, ATH-FUNC-011 | Pass |
| REQ-ATH-03 | Users can book a tour package | Tours | ATH-FUNC-020 | Pass |
| REQ-ATH-04 | Users can complete a booking checkout | Checkout | ATH-FUNC-030, ATH-FUNC-031 | Fail |
| REQ-ATH-05 | Users receive booking confirmation by email | Notifications | ATH-FUNC-040 | Pass |
| REQ-WNY-01 | Owners can create a property listing | Property Listing | WNY-FUNC-001, WNY-FUNC-002 | Pass |
| REQ-WNY-02 | Users can search properties by location and price | Property Search | WNY-FUNC-010, WNY-FUNC-011 | Pass |
| REQ-WNY-03 | Users can filter properties by type and amenities | Property Search | WNY-FUNC-012 | Pass |
| REQ-WNY-04 | Users can contact a property owner/agent | Inquiry | WNY-FUNC-020 | Pass |
| REQ-WNY-05 | Owners can edit and delete their listings | Property Management | WNY-FUNC-030, WNY-FUNC-031 | Blocked |
