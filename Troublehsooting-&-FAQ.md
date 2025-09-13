❓ Troubleshooting & FAQThis is a robust and reliable system, but issues can still arise. This page provides solutions to common problems and answers to frequently asked questions.The systemd service is failing to start. What's wrong?This is often caused by an accidental shutdown or a crash that triggers systemd's failure counter. The service is then prevented from starting again.Solution: Reset the failure counter and try to start the service again.# Reset the failure counter for your service
sudo systemctl reset-failed lighthouse-beacon

# Then start it again
sudo systemctl start lighthouse-beacon

# Check the status to ensure it's running
sudo systemctl status lighthouse-beacon
The lighthouse isn't broadcasting or listening on the correct port.The default configuration uses TCP port 9876 for the listener and UDP port 9001 for the beacon. If you've modified the source code, check your bind() and connect() calls.// In your source code, look for these lines:
// For the listener
server_addr.sin_port = htons(9876);
bind(listen_socket, (sockaddr*)&server_addr, sizeof(server_addr));

// For the beacon
client_addr.sin_port = htons(9001);
connect(udp_socket, (sockaddr*)&client_addr, sizeof(client_addr));
I'm seeing performance degradation.This can be caused by a number of factors, but here's a quick checklist:Check your CPU: Ensure your processor supports AVX2 or AVX-512. The system is designed to use these instructions.Verify sysctl settings: Make sure the network and concurrency tunings from the [Deployment Guide](https://www.google.com/search?q=./Deployment-Guide.md) are active.Monitor with htop: Check for high CPU load or I/O wait.Check for non-optimized builds: Ensure you're running the Release build, not a Debug version.Why is there a unified development cheat sheet?The project is designed to be cross-platform, but the commands for building and running can differ slightly. The cheat sheet provides a quick reference for developers working on either Linux or Windows, ensuring a smooth development experience regardless of the environment.