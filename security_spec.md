# Security Specification - Nexus Justice Firebase Integration

This specification lays out the security invariants and testing payloads for the Nexus Justice Firebase integration.

## 1. Data Invariants

1. **Advocate Integrity**:
   - Only registered users who are authenticated can write to their own advocate profile.
   - Users cannot edit other advocates' records.
   - Critical billing properties like `plan`, `joined`, and `status` can only be altered by authorized administrators.

2. **Temporal Integrity**:
   - Timestamps like `lastLogin` must match the server timestamp or follow the defined ISO format.

3. **Message Boundaries**:
   - Only logged-in members can send messages.
   - The message sender's profile must match the logged-in user's authentication details.

---

## 2. The "Dirty Dozen" Malicious Payloads

The following payloads attempt to bypass Identity, Integrity, or State rules. All of these must be rejected (`PERMISSION_DENIED`).

### Advocate Actions
1. **Unauthenticated Advocate Register**: Anyone registers an advocate record.
2. **Identity Theft**: User changes another advocate's profile data.
3. **Privilege Escalation**: User registers themselves with `status: 'active'`, `plan: 'Elite'` without coupon or admin confirmation.
4. **ID Poisoning / Denial of Wallet**: Passing a massive 2 MB string as the advocate's `state` or `location`.
5. **Junk Document ID**: Injecting non-alphanumeric special characters in the Document ID.
6. **Ghost Key Update**: Attempting to inject extra non-defined properties into an advocate document.

### Chat Actions
7. **Unauthenticated Chat Send**: Guest user tries listing/reading or writing direct chats.
8. **Spoofed Author ID**: User sends message to `/chats/{id}` where `from` says "Admin" or someone else.
9. **Junk Message Delivery**: Message `text` is an array or object instead of a string.
10. **Over-sized Message Delivery**: Message `text` is a massive text block (e.g. >10kb).
11. **Immutability Breach**: An advocate tries editing/deleting historic message documents.
12. **Mass Query Scrape**: Listing all chats without filtering by current user's role or identity.

---

## 3. Pre-flight Security Rules (firestore.rules)

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Default Deny Catch-All
    match /{document=**} {
      allow read, write: if false;
    }

    // Helper functions
    function isSignedIn() {
      return request.auth != null;
    }

    function isOwner(uid) {
      return isSignedIn() && request.auth.uid == uid;
    }

    function isEmailVerified() {
      return isSignedIn() && request.auth.token.email_verified == true;
    }

    function isValidId(id) {
      return id is string && id.size() <= 128 && id.matches('^[a-zA-Z0-9_\\-]+$');
    }

    // Advocate Profiles
    match /advocates/{id} {
      allow read: if isSignedIn();
      allow create, update: if isSignedIn() && isValidId(id) && (
        request.resource.data.email == request.auth.token.email
      );
      allow delete: if false; // Deletions forbidden
    }

    // Chat room or support chats
    match /chats/{id} {
      allow read: if isSignedIn();
      allow create: if isSignedIn() && isValidId(id);
      allow update, delete: if false; // Immutable chats
    }
  }
}
```
