```csharp
        public void Simulation()
        {
            var duration = TimeSpan.FromDays(3);
            var rnd = new Random(1);

            var now = new DateTime(2010, 1, 1, 12, 0, 05);
            var epoch = now + duration;
            var actionQueue = new C5.IntervalHeap<Tuple<DateTime, ActorType>>(new ActionQueueComparer());

            actionQueue.Add(Tuple.Create(now + TimeSpan.FromSeconds(10), ActorType.Timer));

            while(now <= epoch)
            {
                var item = actionQueue.DeleteMin();
                var time = item.Item1;
                var actor = item.Item2;
                // advance time
                now = time;
                log4net.GlobalContext.Properties["vtime"] = now.ToString("yyyy-MM-dd HH:mm:ss.");

                switch(actor) {
                    case ActorType.Timer:
                        timerHandler();
                        actionQueue.Add(Tuple.Create(now+TimeSpan.FromSeconds(10), ActorType.ThroughputIncrementTimer));
                        break;
                    default: throw new Exception();
                }
            }
        }

  enum Actor {
    Timer
  }
```