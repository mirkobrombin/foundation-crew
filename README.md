# crew

Workers that share their jobs, for Foundation programs: connections to a database, processes that do heavy work, or a limit for
how much happens at once.

- `New` makes a `Crew` with a number of places. Start one worker for each of its `Places`.
- `Next` waits for the next job of a place. It gives nothing when there will be no more, and the worker ends.
- `NextWithin` waits only for some time, so that a worker can close what it holds when there is nothing to do.
- `Jobs` takes the jobs. Give each task that has some a clone of it. A job waits until a worker is free.

- `Keep` makes a `Keeper` that holds tasks which come and go, such as one for each request to a server. `Tasks` takes them, and
  each is let go as soon as it has ended. `Close` waits for all of them.

Who was busy last gets the next job first. With little to do, few workers do it all, and the others can rest or close what they
hold. When a worker ends, the others go on without it.

A job that must be answered carries a sender for the answer. When the job is dropped, so is the sender, and whoever waits
notices.

## Use

```
dependency crew ^0.1.0 registry foundation
dependency vec ^0.1.0 registry foundation
```

```foundation
import crew
import std.concurrent
import vec

@concurrent.Transferable()
struct Question {
    Number u64
    Reply Sender<u64>
}

task work($place own crew.Place<Question>) void {
    var current = place
    while true {
        const waiting = current.Next()
        const waited = $waiting.wait()
        const turn = waited else {
            return
        }
        const crew.Turn { Place Job } = turn
        const Question { Number Reply } = Job
        // Whoever asked may have gone in the meantime.
        discard Reply.send(Number * Number)
        current = Place
    }
}

task square($jobs Sender<Question>, number u64) Option<u64> {
    const Channel { sender receiver } = channel<u64>(1)
    const sent = jobs.send(Question { Number = number Reply = sender })
    sent else {
        return .None
    }
    const received = receiver.receive()
    const answer = received else {
        return .None
    }
    .Some(answer)
}

fn main() i32 {
    const four = crew.New<Question>(4)
    const crew.Crew { Jobs Places Sharing } = four
    var places = Places
    var workers = vec.New<Task<void>>()
    while !places.IsEmpty() {
        const place = places.Pop() else {
            return 1
        }
        workers.Push(spawn work($place))
    }
    const asking = spawn square(Jobs.clone(), 12)
    const answer = $asking.wait() else {
        return 1
    }
    if answer != 144 return 1
    0
}
```

## License

MIT OR Apache-2.0.
