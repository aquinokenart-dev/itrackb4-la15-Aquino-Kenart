# Lab Activity 15

F1 Your project answered one question last week and a second one this week. Name both questions, say which one your policy answers, and point at the file that answers the other.

-Last week my movies project answered "who are you?", which is authentication. The auth middleware on the five resource routes in `routes/web.php` handles that. This week it answers "what are you allowed to do?", which is authorisation, and `app/Policies/MoviePolicy.php` answers it by allowing only users whose `role` is `admin` to create, update or delete movies.

F2  role is not in your User model's $fillable, and yet you set it and saved it in Tinker. Explain why both of those are true, and say what $fillable is actually guarding you against.

-`$fillable` in `app/Models/User.php` only filters mass assignment, meaning arrays passed to `User::create()`, `fill()` or `update()`. In Tinker I set `$u->role = 'admin'` as a single property and called `save()`, which is not mass assignment, so `$fillable` did not filter it. Keeping `role` out of `$fillable` stops anyone from making themselves an admin by adding a `role` field to the register form if a future line ever passes request data straight into `create()`.

F3 A signed-in non-admin typing your create address gets a 403. A guest typing the same address gets your login page. Say which layer produced each response, and why the two are deliberately different.

-When a signed-in non-admin types `/movies/create`, the auth middleware lets them through because they are logged in. Then `Gate::authorize('create', Movie::class)` in `MoviesController@create` asks the policy, which refuses with a 403. A guest typing the same address is stopped earlier by the auth middleware and redirected to `/login`, so the policy is never asked. The answers differ on purpose: the guest might be allowed after logging in, but the non-admin is already known and the answer is still no.

F4 Your list and detail pages are still open to everybody, and your policy says so. Explain why that is a decision and not something you forgot.

-`movies.index` and `movies.show` are meant to be a public catalogue that anyone can browse. That is why the auth middleware is only on create, store, edit, update and destroy, and why `viewAny()` and `view()` in `MoviePolicy` return `true`. Writing `true` in the policy records that decision, so the file matches how the project actually behaves.

F5 The same rule is read by your controller and by your list page. What would go wrong if you had written that role check in both places by hand instead of in a policy?

-The `role === 'admin'` rule is written once, in `MoviePolicy`, and read both by `Gate::authorize` in `MoviesController` and by `@can` in `movies/index.blade.php`. If I had written the check by hand in both places, changing the rule later would mean finding every copy. Missing one would leave the page and the controller disagreeing, for example an Edit button that leads to a 403.

F6 What does SESSION_LIFETIME count, what does it not count, and why was there no warning before you found yourself logged out?

-`SESSION_LIFETIME` counts minutes of inactivity since my last request, not total time signed in, so each click resets it. With it set to 1, I was logged out after sitting idle for a minute. There was no warning because the server does not watch the browser; it only finds out the session expired when the next request arrives, and then it sends me to the login page.
