# Event Queue API Reference

This document provides a structured and developer-friendly reference for the event records returned from the Event Admin API.

## 📦 Overview

Below are the event definitions, including their metadata, payload structure, and sample cURL commands. Each event represents an action triggered within the SmartRoute or Cargo modules.

---

## 1. **Packages Transferred**

**Event Name:** `royalx.SmartRoute.Branch.PackagesTransferred.v1`
**Service:** Cargo/BranchOut
**Type:** Branch

### **Payload Structure**

```json
{
  "transferId": "CTF00000000001",
  "fromBranch": { "id": 1, "name": "YGN-NOKA" },
  "toBranch": { "id": 2, "name": "YGN-BTHG" },
  "packageWaybills": [
    { "packageNo": "WB000000001", "waybillNo": "PG000000001" }
  ],
  "dispatchedAt": "2025-11-21T09:05:39.219Z",
  "totalPackages": 1
}
```

### **cURL Example**

```
curl -X POST 'https://sreventadminapi.royalx.biz/api/v1/event-queues/create' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{ "eventName":"royalx.SmartRoute.Branch.PackagesTransferred.v1", ... }'
```

---

## 2. **Init Courier Pull**

**Event Name:** `royalx.SmartRoute.WayGroupCouriers.InitCourierPull.v1`
**Service:** SmartRoute/Assignment
**Type:** Branch

### **Payload Structure**

```json
{
  "WayGroupIds": [86, 87],
  "CourierId": 1295
}
```

---

## 3. **Waygroup Waybill Dispatcher**

**Event Name:** `royalx.SmartRoute.WayGroupCouriers.WaygroupWaybillDispatcher.v1`
**Service:** SmartRoute/Assignment
**Type:** Branch

### **Payload Structure**

```json
{
  "BranchId": 1,
  "PlanDate": "2025-11-22"
}
```

---

## 4. **Waygroup Courier Dispatcher**

**Event Name:** `royalx.SmartRoute.WayGroupCouriers.WaygroupCourierDispatcher.v1`
**Service:** SmartRoute/Assignment
**Type:** Branch

### **Payload Structure**

```json
{
  "BranchId": 1,
  "PlanDate": "2025-11-22",
  "WaygroupIds": [86, 87]
}
```

---

## 5. **Waybill Change Status**

**Event Name:** `royalx.SmartRoute.Waybills.ChangeStatus.v1`
**Service:** SmartRoute/ChangeStatus
**Type:** Branch

### **Payload Structure**

```json
{
  "Status": 1,
  "WaybillNos": ["WB000000001", "WB000000002"]
}
```

---

## 6. **Courier Change Status**

**Event Name:** `royalx.SmartRoute.Couriers.ChangeStatus.v1`
**Service:** SmartRoute/ChangeStatus
**Type:** Branch

### **Payload Structure**

```json
{
  "Status": 1,
  "RexIds": ["REX-2025-0001", "REX-2025-0002"],
  "AssignBranch": "YGN-NOKA"
}
```

---

## 📘 Notes

* All events are submitted via `POST /api/v1/event-queues/create`.
* Ensure `Content-Type: application/json` is included in all requests.
* Timestamps follow ISO 8601 format.

---

If you want to add tables, diagrams, or auto-generate these sections from code, let me know!
