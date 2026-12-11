# Nocens

**Which rollout broke it?**

Nocens is a self-hosted Kubernetes tool that watches rollouts, notices when one
makes the system worse, and works out which rollout caused it, even when the
symptoms show up in a different service.

## The problem

Several services are often updated close together. When errors or slow
responses appear, the service showing them is not always the one that changed.
A bad release in one place can surface two calls away, and the obvious guess,
the newest rollout or the loudest service, can be wrong.

## The idea

1. Record every rollout, and every change to the configuration a service reads.
2. Learn who calls whom from the requests between services.
3. Notice when a service gets worse than its own normal.
4. Follow the calls to the change that explains it.
5. Let a person pause or roll back that change, only where a policy allows it.

## What it is made of

| Part         | For                                            |
|--------------|------------------------------------------------|
| Collector    | Requests, the service graph and rollouts       |
| Detector     | Which services got worse, and the likely cause |
| API          | Incidents, accounts, policies and audit trail  |
| Web console  | A live service map and the incidents           |
| Android app  | The same incidents on a phone                  |
| Controller   | Pause or roll back, within a policy            |

It runs inside your own cluster, so your traffic data stays with you.

## Status

A university senior design project by Rakesh and Hruthik. This page describes
the plan; the code arrives here in the commits that follow.
