---
name: spring-transactional-event-listeners
description: Explains Spring transaction-bound event listener phases, fallback execution, and database transaction behavior. Use when implementing or testing @TransactionalEventListener, fallbackExecution, or transaction-bound event handling.
score: 4
---

# Spring: transaktionsgebundene Event-Listener

## Entscheidung

- `@TransactionalEventListener` verwenden, wenn die Verarbeitung an Commit/Rollback des Publishers gebunden sein muss.
- Ohne aktive Transaktion verwirft Spring das Event standardmäßig still. Für Publisher ohne Transaktion, etwa einen Service-Bus-Handler, `fallbackExecution = true` setzen.
- Schreibt der Fallback-Pfad in die Datenbank, zusätzlich `@Transactional` mit Default `REQUIRED` verwenden: vorhandene Transaktion joinen, sonst eine eröffnen.
- `REQUIRES_NEW` ist dafür falsch: Es suspendiert eine vorhandene fachliche Transaktion und entkoppelt den Listener-Commit. Nur mit einer expliziten fachlichen Forderung nach unabhängigem Commit einsetzen.

```java
@TransactionalEventListener(
    phase = TransactionPhase.BEFORE_COMMIT,
    fallbackExecution = true)
@Transactional
void onEvent(DomainEvent event) {
  // DB write
}
```

## Phasen

- `BEFORE_COMMIT`: läuft vor dem Commit in der Publisher-Transaktion.
- `AFTER_COMMIT`: läuft nach erfolgreichem Commit; dort gestartete Änderungen werden nicht automatisch Teil des bereits abgeschlossenen Commits.
- `fallbackExecution = true`: ohne Transaktion sofort ausführen; mit Transaktion bleibt die gewählte Phase verbindlich.

## Test

Den transaktionslosen Produktionspfad direkt testen. Eine testweite Transaktion kann einen fehlenden Fallback verdecken und den Test falsch-grün machen.

```java
@Test
@Transactional(propagation = Propagation.NOT_SUPPORTED)
void eventFromNonTransactionalPublisher_isHandled() {
  publisherWithoutTransaction.publish();
  assertThat(repository.findExpectedAudit()).isPresent();
}
```

Zusätzlich einen transaktionalen Publisher testen, wenn die Bindung an `BEFORE_COMMIT` fachlich relevant ist.

Quelle: https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html

---

Feedback: report to the PO (Jon) whether this skill helped, what was wrong, outdated or missing, and concrete change wishes. Edit it only on his order.
