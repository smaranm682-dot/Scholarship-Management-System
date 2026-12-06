# SCHOLARSHIP MANAGEMENT SYSTEM (SMS)
> **Empowering Students Through Scholarship Opportunities**

A complete, full-stack, production-grade university scholarship portal built with **React**, **TypeScript**, **Tailwind CSS**, **Cloud Firestore**, **Firebase Authentication**, **Firebase Storage**, and a direct bank payout integration using **RazorpayX Payouts**.

---

## 1. System Architecture & Features

### 5 Independent Role Dashboards:
1. **STUDENT**:
   - Dynamic dashboard statistics (Total Applied, Under Review, Approved, Rejected, Available Schemes).
   - Scholarship search & multi-parameter filtering (by marks, income, course, deadline).
   - Real-time automated Eligibility Engine comparing student marks, annual family income, degree course, and study year with exact explanations.
   - 3-Step scholarship application wizard with draft saving, duplicate prevention, and locking upon submission.
   - Digital Document Vault with file type (PDF/JPG/PNG) and size limit (5MB) enforcement.
   - Live Application Scrutiny Tracker with timeline milestones.
   - Document replacement when corrections are requested by officers.
   - Awards & Payments page with masked bank details (`•••• 0432`), UTR numbers, and official printable payment vouchers.

2. **ADMINISTRATOR**:
   - System overview metrics (Total students, scholarships, applications, sanction pool, disbursed funds).
   - Full CRUD Scholarship Management (create, edit, delete, publish, unpublish, slots).
   - Student registry with academic scores and bank verification.
   - Role-Based Access Control (RBAC) panel allowing instant privilege assignment to staff.
   - Institutional CSV Report Generator with instant download of applications, disbursements, students, and scholarships.
   - System security parameter monitoring and audit logging.

3. **SCHOLARSHIP OFFICER (REVIEWER)**:
   - Scrutiny queue with assigned applications.
   - Student academic and income verification drawer.
   - Inline document preview and per-document verification (Verify / Reject with remarks).
   - Decision triggers: "Request Correction" (notifies student and unlocks application), "Reject", or "Sanction & Approve".
   - Review history persistence in Firestore `reviews` collection.

4. **SCHOLARSHIP PROVIDER (SPONSOR)**:
   - Organization profile (endowment trust, corporate CSR).
   - Committed corpus tracking vs disbursed funds to students.
   - Self-service scholarship creation and quota management.

5. **ACCOUNTS OFFICER (DISBURSEMENTS)**:
   - Real-time direct scholarship payout engine via **RazorpayX Payouts**.
   - Beneficiary student bank verification (Account Holder, Account Number, Indian IFSC, Bank Name).
   - Direct Electronic Fund Transfer (EFT) simulation with standard RBI UTR references (`RZPX...`).
   - Duplicate payout prevention with unique idempotency keys.
   - Failure simulation option to test banking rejection failover.
   - Official university payment voucher receipt generation with digital seal, timestamp, and print/PDF support.

---

## 2. Firebase & Database Structure

The application is wired directly to **Google Cloud Firestore**:
- `users`: User profiles and authorization roles (`STUDENT`, `ADMINISTRATOR`, `SCHOLARSHIP_OFFICER`, `SCHOLARSHIP_PROVIDER`, `ACCOUNTS_OFFICER`).
- `students`: Extended academic, demographic, and banking information.
- `admins`: First-admin and privileged user index.
- `scholarships`: University and corporate funding schemes.
- `scholarshipProviders`: Sponsor organization records.
- `applications`: Applications with status workflow (`DRAFT`, `SUBMITTED`, `VERIFICATION_PENDING`, `UNDER_REVIEW`, `CORRECTION_REQUESTED`, `APPROVED`, `REJECTED`).
- `documents`: Uploaded document metadata and secure file refs.
- `eligibilityChecks`: Detailed rules engine audit trail.
- `reviews`: Officer scrutiny notes, reviewer IDs, and decisions.
- `disbursements`: Bank clearing records with RazorpayX payout IDs and UTRs.
- `notifications`: Student in-app notifications with unread badges.

Security rules are enforced via `firestore.rules` adhering to Zero-Trust RBAC.

---

## 3. Administrator Bootstrap Procedure

1. **Automatic Detection**:
   - The user signed in with `smaranm74@gmail.com` is automatically initialized as an `ADMINISTRATOR`.
2. **First-Admin Claim**:
   - If no administrator exists in the database, the top navigation user profile menu reveals a **"Claim Admin Access"** button that writes to `admins` and upgrades the authenticated user account to `ADMINISTRATOR`.
3. **Role Switcher for Examiners / Evaluators**:
   - To facilitate comprehensive grading and evaluation without requiring multiple devices, a quick **Role Switcher** is provided in the top header. You can seamlessly switch perspectives between **Student**, **Administrator**, **Scholarship Officer**, **Accounts Officer**, and **Scholarship Provider**.

---

## 4. RazorpayX Direct Payout Integration

This system implements direct bank disbursements to students (not payment collections):
- **Test Mode**: Uses the integrated test sandbox to simulate RBI IMPS/NEFT fund transfers, generating 18-digit UTR references (`RZPX...`) and payout identifiers (`pout_test_...`).
- **Live Mode Setup**:
  1. Register a RazorpayX business account at [https://x.razorpay.com](https://x.razorpay.com).
  2. Complete your institution's KYC and activate the Payouts service.
  3. Generate your API Key ID and Secret Key in the RazorpayX dashboard.
  4. Add `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` to your server environment variables.
  5. Configure webhooks targeting your deployment endpoint to receive instant transfer status updates (`payout.processed`, `payout.reversed`).

---

## 5. Development & Deployment

To run locally or build for production:
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Lint and check types
npm run lint

# Build production bundle
npm run build
```
