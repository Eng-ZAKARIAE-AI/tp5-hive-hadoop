# Stop and delete the Docker containers, network, volumes, and images
docker compose down -v --rmi all

# Delete the project folder permanently
cd C:\Users\eniad\Desktop
Remove-Item -Path "C:\Users\eniad\Desktop\Qatra" -Recurse -Forc

# Clear Docker build cache (optional)

docker builder prune -f

# Clear your PowerShell command history

Remove-Item (Get-PSReadlineOption).HistorySavePath -ErrorAction SilentlyContinue
Clear-History

# Clean up Git/SSH traces (if you used them on this machine)
git config --global --unset user.name
git config --global --unset user.email

