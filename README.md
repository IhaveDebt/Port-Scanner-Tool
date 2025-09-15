package main

import (
	"flag"
	"fmt"
	"net"
	"sync"
	"time"
)

func scan(host string, port int, timeout time.Duration) bool {
	address := fmt.Sprintf("%s:%d", host, port)
	conn, err := net.DialTimeout("tcp", address, timeout)
	if err != nil {
		return false
	}
	conn.Close()
	return true
}

func main() {
	host := flag.String("host", "127.0.0.1", "host to scan")
	start := flag.Int("start", 1, "start port")
	end := flag.Int("end", 1024, "end port")
	timeoutMs := flag.Int("t", 200, "timeout ms per port")
	flag.Parse()

	fmt.Printf("Scanning %s ports %d-%d\n", *host, *start, *end)
	var wg sync.WaitGroup
	results := make(chan int, (*end-*start)+1)
	sem := make(chan struct{}, 200) // concurrency limit

	for p := *start; p <= *end; p++ {
		wg.Add(1)
		go func(port int) {
			defer wg.Done()
			sem <- struct{}{}
			open := scan(*host, port, time.Millisecond*time.Duration(*timeoutMs))
			<-sem
			if open {
				results <- port
			}
		}(p)
	}

	go func() {
		wg.Wait()
		close(results)
	}()

	var openPorts []int
	for port := range results {
		openPorts = append(openPorts, port)
		fmt.Printf("Open: %d\n", port)
	}
	fmt.Printf("Scan complete. %d open ports found.\n", len(openPorts))
}
