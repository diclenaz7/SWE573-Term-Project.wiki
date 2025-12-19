# The Hive — User Acceptance Testing (UAT) Plan & Results



---

## 1. UAT Environment

| Item | Description |
|---|---|
| Deployment URL | https://django-app-494208442673.europe-west1.run.app |
| Backend | Django (Cloud Run) |
| Database | PostgreSQL |
| Containerization | Docker |
| Test Type | End-to-end user testing |

---

## 2. Test Users

| Role | Username | Password |
|---|---|---|
| User A | pet_lover | testpass123 |
| User B | new_parent | testpass123 |

---

## 3. UAT Plan (Test Scenarios)

| ID | Scenario | Expected Outcome |
|---|---|---|
| UAT-01 | User registration | User account is created successfully |
| UAT-02 | Login / logout | User can log in and log out |
| UAT-03 | Create offer | Offer is created and visible |
| UAT-04 | Create need | Need is created and visible |
| UAT-05 | Browse feed | Offers and needs are listed correctly |
| UAT-06 | Messaging | Users can message within offer/need context |
| UAT-07 | Create handshake | Handshake is created between two users |
| UAT-08 | Honey provisioning | Honey is reserved after handshake creation |
| UAT-09 | Complete handshake | Honey is transferred after completion |
| UAT-10 | Cancel handshake | Provisioned honey is released |
| UAT-11 | Profile view | User profile displays posts and handshakes |
| UAT-12 | Map view | Offers/needs are shown on the map (if implemented) |

---

## 4. UAT Results Summary

| ID | Scenario | Status | Notes |
|---|---|---|---|
| UAT-01 | User registration | PASS |  |
| UAT-02 | Login / logout | PASS |  |
| UAT-03 | Create offer | PASS |  |
| UAT-04 | Create need | PASS |  |
| UAT-05 | Browse feed | PASS |  |
| UAT-06 | Messaging | PASS | Contextual chat works |
| UAT-07 | Create handshake | PASS |  |
| UAT-08 | Honey provisioning | PASS | Honey reserved correctly |
| UAT-09 | Complete handshake | FAIL | Complete handshake not available |
| UAT-10 | Cancel handshake | FAIL | Cancel not available |
| UAT-11 | Profile view | PASS |  |
| UAT-12 | Map view | PASS | |


