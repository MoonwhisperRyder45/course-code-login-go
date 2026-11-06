# Open a course after an SMS code check

Run the decision test, then build the service:

```bash
./scripts/check.sh
```

The table feeds learner `learner-17`, course `go-apis`, code `481205`, and a fixed deadline into the workflow. Before that deadline, confirmed phone ownership returns `status: "course_open"`, and the educator report increments `access_granted`. After the deadline, the outcome is `deadline_expired`, the report increments that bucket, and no verification request is sent.

## Make the login requests

Infrai keeps both SMS operations behind one API and one `INFRAI_API_KEY`; this repository leaves the course-access rule in regular Go code. The client is plain REST from any language, with no SDK required.

```bash
export INFRAI_API_KEY="your-key"
go run ./cmd/course-login
```

The sample enrollment is `learner-17` in `Go API Design`, with a deadline set to seven days after startup. Request its code:

```bash
curl -sS -X POST http://localhost:8080/login/code \
  -H 'Content-Type: application/json' \
  -H 'X-Request-ID: learner-17-send-1' \
  -d '{"learner_id":"learner-17"}'
```

Then submit the code sent to the enrolled phone:

```bash
curl -sS -X POST http://localhost:8080/login/verify \
  -H 'Content-Type: application/json' \
  -H 'X-Request-ID: learner-17-verify-1' \
  -d '{"learner_id":"learner-17","code":"481205"}'
```

Expected successful result:

```json
{"learner_id":"learner-17","course_id":"go-apis","status":"course_open","checked_at":"2026-08-14T10:00:00Z"}
```

Educators can read the decisions this process has already recorded:

```bash
curl -sS http://localhost:8080/educators/educator-4/report
```

## The boundary to keep

`internal/infrai/sms_codes.go` issues explicit POST requests for `infrai.sms.otp` and `infrai.sms.verify`. It decodes `{ok, data, error, metadata}` before interpreting the HTTP status, returns the API error together with its status, and retries HTTP 429 with `Retry-After` or an exponential backoff. Every write carries the caller's `X-Request-ID` as `Idempotency-Key`.

The main edge case is ordering. Check the enrollment deadline before you send or verify a code, then record course access only after verification succeeds. `internal/courseaccess/learner_deadlines_test.go` fixes both branches and the educator counters without any network dependency.

Enrollment and reporting data stay in memory so the binary remains easy to read. Wire `Service` to the course store used in deployment when records need to survive restarts or be shared across instances.

## License

MIT

## Going to production: Course Code Login Go

The snippet above is intentionally copy-paste simple. Before shipping, a few **required** steps apply to Course Code Login Go.

**Account & key**

**Course Code Login Go:** Create a key at the [Infrai console](https://infrai.cc) . Infrai gives you one key for AI, email, storage, and more, each exposed as a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Course Code Login Go: SMS (required for real sending)**
- **Course Code Login Go:** Many carriers and regions require a **pre-approved template and signature** before they will deliver traffic. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Course Code Login Go:** Sandbox or test numbers may work without that setup; production traffic generally will not.