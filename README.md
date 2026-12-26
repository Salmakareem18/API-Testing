# DerasaX API Testing Project

A portfolio-ready API testing project for **DerasaX.Api v1.0**, built from its published OpenAPI 3.0.4 specification and packaged as an importable Postman Collection v2.1. The project covers every documented operation with automated assertions, dynamic test data, request chaining, and a full scenario matrix.

## Contents

1. [Project Overview](#1-project-overview)
2. [Tools Used](#2-tools-used)
3. [API Modules](#3-api-modules)
4. [API Endpoints](#4-api-endpoints)
5. [Testing Scope](#5-testing-scope)
6. [Test Scenarios and Coverage](#6-test-scenarios-and-coverage)
7. [Automated Assertions](#7-automated-assertions)
8. [Project Structure](#8-project-structure)
9. [How to Run the Collection](#9-how-to-run-the-collection)
10. [Test Execution Results](#10-test-execution-results)
11. [Known Issues and Findings](#11-known-issues-and-findings)
12. [Security and Configuration](#12-security-and-configuration)
13. [Key Skills Demonstrated](#13-key-skills-demonstrated)

---

## 1. Project Overview

**Target API:** `http://derasax.runasp.net` (`DerasaX.Api`, version 1.0, OpenAPI 3.0.4)  
**Spec location:** `http://derasax.runasp.net/swagger/v1/swagger.json`

The API exposes an educational content domain: grades, subjects, units, lessons, lesson materials, quizzes, notifications, and account token management. It uses a global HTTP Bearer JWT security scheme.

The objectives of this project are to:

- Cover **100% of the 36 documented operations** without inventing endpoints or parameters.
- Provide **257 independently named test requests** organized by module and endpoint.
- Automate status-code, response-time, JSON-format, and scenario-specific assertions on every request.
- Use dynamic variables and request chaining so created IDs and tokens flow between requests instead of being hard-coded.
- Explicitly flag every expectation that cannot be derived from the specification, because the Swagger document declares only `200 OK` responses with no response or error schemas.

## 2. Tools Used

| Tool | Purpose in this project |
| --- | --- |
| Postman Collection v2.1 (`DerasaX-Postman-Collection.json`) | Importable collection containing 8 module folders, 36 endpoints, and 257 requests with pre-request and test scripts |
| Postman Environment (`DerasaX-Postman-Environment.json`) | Separate, importable environment with 18 configurable variables (base URL, credentials, tokens, IDs, test data) |
| Postman JavaScript scripting (`pm.*` API) | 257 pre-request scripts for unique data generation and 257 test scripts for automated assertions and variable chaining |
| Postman Collection Runner | Executes the full collection or selected folders and reports passed/failed assertions |
| OpenAPI / Swagger specification | Single source of truth for paths, methods, parameters, request schemas, enums, and the Bearer security scheme |
| PowerShell | Generated and validated the collection/environment JSON, cross-checked all operations against the spec, and executed read-only HTTP probes |

No CI/CD integration, mocking tool, or external test runner is part of this repository.

## 3. API Modules

The collection mirrors the 8 tags declared in the OpenAPI specification:

| Folder / Module | Endpoints | Requests | Scope |
| --- | ---: | ---: | --- |
| `Account` | 3 | 22 | Login, token refresh, token revocation |
| `Grades` | 5 | 39 | Grade CRUD and grade lookup |
| `LessonMaterial` | 4 | 31 | Lesson material CRUD (`AttachmentType` 1–5) |
| `Lessons` | 4 | 27 | Lesson CRUD under units |
| `Notifications` | 4 | 23 | Pagination, unread count, read state transitions |
| `Quiz` | 6 | 49 | Quiz CRUD, `QuizType`/`DifficultyLevel` 1–3, type filtering |
| `Subjects` | 6 | 40 | Subject CRUD with image upload, search, pagination |
| `Units` | 4 | 26 | Unit CRUD under subjects |
| **Total** | **36** | **257** | All 8 documented API modules |

## 4. API Endpoints

Paths below are taken from the OpenAPI specification. In the collection, path and query values are substituted with Postman variables such as `{{gradeId}}` and `{{subjectId}}`.

| Module | Method | Endpoint Path | Description | Authentication Required |
| --- | --- | --- | --- | --- |
| Account | POST | `/api/Account/login` | Authenticate with `LoginDto` (`userID`, `password`) | No (no-auth override in collection) |
| Account | GET | `/api/Account/RefreshToken` | Refresh the current token; no parameters declared | Yes — Bearer |
| Account | POST | `/api/Account/RevokeToken` | Revoke a token supplied in `RevokeTokenDto` (`token`) | Yes — Bearer |
| Grades | GET | `/api/Grades/GetAllGrades` | Retrieve all grades | Yes — Bearer |
| Grades | GET | `/api/Grades/GetGradeById` | Retrieve a grade by `id` query parameter | Yes — Bearer |
| Grades | POST | `/api/Grades/AddGrade` | Create a grade from `AddGradeDto` (`name`) | Yes — Bearer |
| Grades | PUT | `/api/Grades/UpdateGrade` | Update a grade from `GetGradeDto` (`id`, `name`) | Yes — Bearer |
| Grades | DELETE | `/api/Grades/DeleteGrade` | Delete a grade by `id` query parameter | Yes — Bearer |
| LessonMaterial | GET | `/api/LessonMaterial/GetMaterialByLessonId` | Retrieve materials for a lesson by `id` | Yes — Bearer |
| LessonMaterial | POST | `/api/LessonMaterial/AddMaterial` | Add material via multipart form (`Title`, `Url`, `Type`, `LessonId`) | Yes — Bearer |
| LessonMaterial | PUT | `/api/LessonMaterial/UpdateMaterial` | Update material via multipart form (`Id`, `Title`, `Url`, `Type`, `LessonId`) | Yes — Bearer |
| LessonMaterial | DELETE | `/api/LessonMaterial/DeleteMaterial` | Delete material by `id` query parameter | Yes — Bearer |
| Lessons | GET | `/api/Lessons/GetLessonsByUnitId` | Retrieve lessons for a unit by `id` | Yes — Bearer |
| Lessons | POST | `/api/Lessons/AddLesson` | Add lesson via multipart form (`Title`, `Content`, `UnitId`) | Yes — Bearer |
| Lessons | PUT | `/api/Lessons/UpdateLesson` | Update lesson via multipart form (`Id`, `Title`, `Content`, `UnitId`) | Yes — Bearer |
| Lessons | DELETE | `/api/Lessons/DeleteLesson` | Delete lesson by `id` query parameter | Yes — Bearer |
| Notifications | GET | `/api/Notifications` | Retrieve notifications; `page` (default 1), `pageSize` (default 20) | Yes — Bearer |
| Notifications | GET | `/api/Notifications/unread-count` | Retrieve the unread notification count | Yes — Bearer |
| Notifications | PATCH | `/api/Notifications/{id}/read` | Mark one notification as read | Yes — Bearer |
| Notifications | PATCH | `/api/Notifications/read-all` | Mark all notifications as read | Yes — Bearer |
| Quiz | GET | `/api/Quiz/GetAllQuizzes` | Retrieve all quizzes | Yes — Bearer |
| Quiz | GET | `/api/Quiz/GetQuizById` | Retrieve a quiz by `id` query parameter | Yes — Bearer |
| Quiz | GET | `/api/Quiz/GetQuizzesByType` | Filter quizzes by `referenceId` and `type` | Yes — Bearer |
| Quiz | POST | `/api/Quiz/AddQuiz` | Create a quiz from `AddQuizDto` (`difficulty`, `timeLimitMinutes`, `type`, `lessonId`, `subjectId`) | Yes — Bearer |
| Quiz | PUT | `/api/Quiz/UpdateQuiz` | Update a quiz from `GetQuizDto` (`id` plus `AddQuizDto` fields) | Yes — Bearer |
| Quiz | DELETE | `/api/Quiz/DeleteQuiz` | Delete a quiz by `id` query parameter | Yes — Bearer |
| Subjects | GET | `/api/Subjects/GetSubjects` | Search/paginate subjects (`Search`, `PageNumber`, `PageSize`) | Yes — Bearer |
| Subjects | GET | `/api/Subjects/GetSubjectById/{id}` | Retrieve a subject by path `id` | Yes — Bearer |
| Subjects | GET | `/api/Subjects/GetSubjectsByGradeIdAsync` | Retrieve subjects for a grade by `id` | Yes — Bearer |
| Subjects | POST | `/api/Subjects/AddSubject` | Add subject via multipart form (`Name`, `Description`, `ImageUrl` binary, `GradeId`) | Yes — Bearer |
| Subjects | PUT | `/api/Subjects/UpdateSubject` | Update subject via multipart form (`Id`, `Name`, `Description`, `ImageUrl`, `GradeId`) | Yes — Bearer |
| Subjects | DELETE | `/api/Subjects/DeleteSubject/{id}` | Delete a subject by path `id` | Yes — Bearer |
| Units | GET | `/api/Units/GetUnitsBySubjectId` | Retrieve units for a subject by `id` | Yes — Bearer |
| Units | POST | `/api/Units/AddUnit` | Add unit via multipart form (`Title`, `SubjectId`) | Yes — Bearer |
| Units | PUT | `/api/Units/UpdateUnit` | Update unit via multipart form (`Id`, `Title`, `SubjectId`) | Yes — Bearer |
| Units | DELETE | `/api/Units/DeleteUnit` | Delete a unit by `id` query parameter | Yes — Bearer |

*Authentication note:* the specification declares `security: [{ "Bearer": [] }]` at document level with no per-operation overrides. The collection applies Bearer `{{accessToken}}` by default and overrides `POST /api/Account/login` with `no-auth`.

## 5. Testing Scope

The implemented tests cover the following categories (257 requests total):

| Category | Requests | What is actually tested |
| --- | ---: | --- |
| Positive | 40 | Valid authenticated CRUD, retrieval, pagination, search, login, token refresh/revoke |
| Negative | 77 | Missing required identifiers/fields, null values, empty strings, non-existing GUIDs, invalid ID format, malformed JSON, invalid data types, invalid credentials |
| Boundary | 43 | Enum minimum/maximum values (`AttachmentType` 1/5, `QuizType` and `DifficultyLevel` 1/3), out-of-range enum values (0, 4, 6, 9), pagination at 0 / negative / large values, `timeLimitMinutes` 0 / -1 / 1, empty and long strings (500 and 5,000 characters) |
| Security | 76 | No-token, invalid-token (`{{invalidToken}}`) and expired-token (`{{expiredToken}}`) checks, undeclared extra fields (`additionalProperties: false` DTOs), password echo check, unauthenticated create/delete/patch rejection |
| Business logic | 21 | Duplicate name handling, repeated DELETE, repeated notification read, non-existing parent references, verification of created/updated records |

Additional cross-cutting coverage:

- **Response time validation:** every request asserts `pm.response.responseTime` is below 5000 ms.
- **JSON format validation:** 178 requests assert JSON parseability where a JSON response is expected.
- **Request chaining:** created IDs and tokens are captured from responses into environment variables and reused in dependent requests.

**Not covered:** load/performance testing, role-based authorization tests (the spec declares only one Bearer scheme and no roles), schema-conformance assertions (no response schemas are documented), and destructive security testing.

## 6. Test Scenarios and Coverage

### Overall distribution

| Dimension | Count |
| --- | ---: |
| Endpoints / requests | 36 / 257 |
| Positive / Negative / Boundary / Security / Business | 40 / 77 / 43 / 76 / 21 |
| Priority: High / Medium / Low | 172 / 82 / 3 |
| Pre-request scripts / test scripts | 257 / 257 |

Test case IDs follow `<EndpointKey>-<CategoryLetter><NN>`, for example `G3-N02` (Grades → Add Grade → Negative case 02), with `P` Positive, `N` Negative, `B` Boundary, `S` Security, and `L` Business logic. Full details for all 257 cases, including test data, preconditions, steps, expected results, and a blank Actual Result column, are in `DerasaX-API-Test-Scenarios.md`.

### Representative scenarios by module

Expected results below reflect the actual assertions in the collection. Where a single code is not documented by Swagger, the collection accepts a documented set of plausible outcomes and flags the assumption inline.

#### Account (22 requests)

| Test Case ID | Scenario | Category | Expected Result |
| --- | --- | --- | --- |
| A1-P01 | Login - Valid Credentials | Positive | `200`; response JSON; password not echoed; token saved to `{{accessToken}}` |
| A1-N06 | Login - Invalid Credentials | Negative | `400`; `message = "UserID or Password is incorrect"`, `isAuthenticated = false` |
| A1-N08 | Login - Malformed JSON | Negative | `400` |
| A1-S01 | Login - Extra Field - Mass Assignment | Security | `400` or `200` (undocumented behaviour; manual verification required) |
| A2-P01 | Refresh Token - Valid Refresh Token | Positive | `200`; refreshed token chained |
| A2-S01 | Refresh Token - No Token | Security | `401` with `message = "Invalid token"` |
| A3-N01 | Revoke Token - Invalid Token | Negative | `400`; response contains `Token is invalid` |

#### Grades (39 requests)

| Test Case ID | Scenario | Category | Expected Result |
| --- | --- | --- | --- |
| G1-P01 | Get All Grades - Valid Request | Positive | `200`; JSON |
| G3-P01 | Add Grade - Valid Data | Positive | `200`; new id chained to `{{gradeId}}` |
| G3-N02 | Add Grade - Missing Field | Negative | `400`; problem-details `errors.Name` present (verified live) |
| G3-L01 | Add Grade - Duplicate Name | Business | `200`, `400`, or `409` (assumption) |
| G4-P01 | Update Grade - Valid Data | Positive | `200`; JSON |
| G4-L01 | Update Grade - Verify Updated Grade | Business | `200`; updated name reflected in response |
| G5-P01 | Delete Grade - Valid Created Grade | Positive | `200` or `204`, scoped to test-created id |
| G5-S01 | Delete Grade - No Token | Security | Rejected (`401`, `403`, or `500`); no deletion |

#### LessonMaterial (31 requests)

| Test Case ID | Scenario | Category | Expected Result |
| --- | --- | --- | --- |
| LM2-P01 | Add Material - Valid Data | Positive | `200`; new id chained to `{{materialId}}` |
| LM2-B01 / LM2-B02 | Minimum / Maximum Enum Type (`Type=1` / `Type=5`) | Boundary | `200` |
| LM2-B03 / LM2-B04 | Enum Below Minimum (`0`) / Above Maximum (`6`) | Boundary | `200` or `400` (assumption) |
| LM2-L01 | Add Material - Non-existing Lesson ID | Business | `200`, `400`, or `404` (assumption) |
| LM3-P01 | Update Material - Valid Data | Positive | `200`; JSON |
| LM4-L01 | Delete Material - Repeated Delete | Business | `200` or `404` (idempotency assumption) |

#### Lessons (27 requests)

| Test Case ID | Scenario | Category | Expected Result |
| --- | --- | --- | --- |
| L1-P01 | Get Lessons By Unit Id - Valid Unit ID | Positive | `200`; JSON |
| L2-P01 | Add Lesson - Valid Data | Positive | `200`; new id chained to `{{lessonId}}` |
| L2-B02 | Add Lesson - Maximum Length Content (5,000 chars) | Boundary | `200` or `400` (no documented limit) |
| L2-L01 | Add Lesson - Non-existing Unit ID | Business | `200`, `400`, or `404` (assumption) |
| L3-N02 | Update Lesson - Missing ID | Negative | `200` or `400` (assumption) |
| L4-S01 | Delete Lesson - No Token | Security | Rejected; no deletion |

#### Notifications (23 requests)

| Test Case ID | Scenario | Category | Expected Result |
| --- | --- | --- | --- |
| N1-P01 | Get Notifications - Default Pagination (`page=1`, `pageSize=20`) | Positive | `200`; JSON |
| N1-B01 / N1-B03 | Page Zero / Page Size Zero | Boundary | `200` or `400` (assumption) |
| N1-N01 | Non-numeric Page | Negative | `200`, `400`, or `500` (assumption) |
| N1-S01 | Get Notifications - No Token | Security | `401` (verified live) |
| N2-S01 | Get Unread Count - No Token | Security | `401` (verified live) |
| N3-P01 | Mark Notification Read - Valid Notification ID | Positive | `200`; JSON |
| N3-L01 | Mark Notification Read - Repeated Read | Business | `200` (idempotency assumption) |
| N4-S01 | Mark All Read - No Token | Security | Rejected (`401`, `403`, or `500`); no modification |

#### Quiz (49 requests)

| Test Case ID | Scenario | Category | Expected Result |
| --- | --- | --- | --- |
| Q3-P01 / Q3-B01 | Get Quizzes By Type - Type 1 / Maximum Type 3 | Positive / Boundary | `200`; JSON |
| Q3-B02 / Q3-B03 | Type 0 / Type 4 (outside documented 1–3) | Boundary | `200` or `400` (assumption) |
| Q4-P01 | Add Quiz - Valid All Fields | Positive | `200`; new id chained to `{{quizId}}` |
| Q4-B01 / Q4-B02 | Minimum / Maximum enum values, `timeLimitMinutes=1` / `120` | Boundary | `200` |
| Q4-B04 | Add Quiz - Negative Time Limit (`-1`) | Boundary | `200` or `400` (assumption) |
| Q4-N02 / Q4-N03 | Missing Difficulty / Missing Type | Negative | `200` or `400` (assumption) |
| Q5-S01 | Update Quiz - Extra Field - Mass Assignment | Security | `200` or `400` (assumption) |
| Q6-L02 | Delete Quiz - Repeated Delete | Business | `200` or `404` (assumption) |

#### Subjects (40 requests)

| Test Case ID | Scenario | Category | Expected Result |
| --- | --- | --- | --- |
| S1-P01 / S1-P02 | No Parameters / Valid Search And Pagination | Positive | `200`; JSON |
| S2-L01 | Get Subject By Id - Verify Created Subject | Business | `200`; created subject retrievable |
| S4-P01 | Add Subject - Valid Data With File | Positive | `200`; new id chained to `{{subjectId}}` |
| S4-P02 | Add Subject - Valid Data Without File | Positive | `200` (image optionality assumption) |
| S4-L01 | Add Subject - Non-existing Grade ID | Business | `200`, `400`, or `404` (assumption) |
| S6-S01 | Delete Subject - No Token | Security | Rejected; no deletion |

#### Units (26 requests)

| Test Case ID | Scenario | Category | Expected Result |
| --- | --- | --- | --- |
| U1-L01 | Get Units By Subject Id - Verify Created Unit | Business | `200`; created unit appears in list |
| U2-P01 | Add Unit - Valid Data | Positive | `200`; new id chained to `{{unitId}}` |
| U2-N02 | Add Unit - Missing Subject ID | Negative | `200` or `400` (assumption) |
| U3-N01 | Update Unit - Non-existing ID | Negative | `200` or `404` (assumption) |
| U4-L01 | Delete Unit - Repeated Delete | Business | `200` or `404` (assumption) |

## 7. Automated Assertions

Every one of the 257 requests contains both a `prerequest` script and a `test` script written in Postman's JavaScript sandbox.

| Assertion | Requests | Implementation |
| --- | ---: | --- |
| Expected status code | 257 | `pm.expect(pm.response.code).to.be.oneOf([...])` with codes specific to the scenario |
| Response time | 257 | `pm.expect(pm.response.responseTime).to.be.below(5000)` |
| JSON parseability | 178 | `pm.response.to.be.json` (applied where a JSON response is expected) |
| Scenario-specific checks | 27 | Error messages, validation fields, password non-echo, unauthenticated write rejection, created/updated data verification |
| Chained variable extraction | 9 | Tolerant search of common token/ID field names; logs a warning when the undocumented response shape is absent |

Real example from `[POST] Add Grade - Missing Field` (`G3-N02`), with no sensitive data:

```javascript
// Test Case: G3-N02 | Type: Negative | Priority: High
// Assumption / verification note: Verified live: returns application/problem+json with
// errors.Name = ["The Name field is required."]. Swagger does not declare this required field.

pm.test("Status code is expected", function () {
    pm.expect(pm.response.code).to.be.oneOf([400]);
});

pm.test("Response time is under 5000 ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(5000);
});

// Endpoint- and scenario-specific assertions
pm.test("Validation error names the missing field", function () {
    pm.response.to.be.json;
    var j = pm.response.json();
    pm.expect(j.status).to.eql(400);
    pm.expect(j).to.have.property("errors");
    pm.expect(j.errors).to.have.property("Name");
});
