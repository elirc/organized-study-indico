# Fake Code Contrasts

## 1. Coupling UI shape to DB shape

```ts
// Illustrative fake code: not from this repo.
await api.post('/register', finalFormState);
```

Better shape:

```ts
// Illustrative fake code: not from this repo.
const cleaned = omit(hiddenFields, stripUiOnlyFlags(finalFormState));
await api.post('/register', cleaned);
```

Why: the real repo strips hidden/UI-only data in `RegistrationFormSubmission.jsx:174-180`.

## 2. Trusting hidden fields from the browser

```py
# Illustrative fake code: not from this repo.
data = parser.parse(schema_cls())
save(data)
```

Better shape:

```py
# Illustrative fake code: not from this repo.
loosely_parsed = parser.parse(schema_cls(partial=True))
hidden = compute_hidden_fields(loosely_parsed)
save(parser.parse(schema_cls(exclude=hidden)))
```

Why: `util.py:1175-1199`.

## 3. Missing permission filter

```py
# Illustrative fake code: not from this repo.
registration = Registration.get(request.view_args['registration_id'])
```

Better shape:

```py
# Illustrative fake code: not from this repo.
registration = Registration.query.with_parent(regform).filter_by(id=registration_id).first_or_404()
```

Why: `checkin.py:104-111`.

## 4. N+1 serialization

```py
# Illustrative fake code: not from this repo.
return jsonify([serialize(reg) for reg in Registration.query.all()])
```

Better shape:

```py
# Illustrative fake code: not from this repo.
regs = Registration.query.options(selectinload('data').joinedload('field_data')).all()
return jsonify([serialize(reg) for reg in regs])
```

Why: `checkin.py:82-89`.

## 5. Side effect in unreliable place

```py
# Illustrative fake code: not from this repo.
db.session.add(obj)
send_email(...)
db.session.commit()
```

Better shape:

```py
# Illustrative fake code: not from this repo.
db.session.add(obj)
queue_email(...)
# outer request wrapper commits, then flushes queue
```

Why: `web/rh.py:307-317`, `notifications.py:35-108`.

## 6. Swallowing cleanup errors

```py
# Illustrative fake code: not from this repo.
try:
    file.delete()
except Exception:
    pass
```

Better shape:

```py
# Illustrative fake code: not from this repo.
try:
    file.delete()
except StorageReadOnlyError:
    rollback()
    mark_failed()
    log_warning()
```

Why: `files/tasks.py:38-45`.

## 7. Overusing unsafe casts / “just trust the string”

```py
# Illustrative fake code: not from this repo.
uuid = request.args['token']
```

Better shape:

```py
# Illustrative fake code: not from this repo.
uuid = secure_serializer.loads(request.args['token'], salt='file-download', max_age=86400)
```

Why: `files/controllers.py:103-106`.

## 8. Casual public-contract change

```py
# Illustrative fake code: not from this repo.
return {'checked_in': checked_in}
```

Better shape:

```py
# Illustrative fake code: not from this repo.
return CheckinRegistrationSchema().jsonify(registration)
```

Why: `checkin.py:113-123`.
