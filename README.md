from http.server import BaseHTTPRequestHandler, HTTPServer
import json
import platform

class HealthCheckHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header('Content-type', 'application/json')
        self.end_headers()

        system_data = {
            "status": "OK",
            "microservice_name": "SysHealth API",
            "os": platform.system(),
            "os_release": platform.release(),
            "architecture": platform.machine()
        }

        self.wfile.write(json.dumps(system_data).encode('utf-8'))

def run(server_class=HTTPServer, handler_class=HealthCheckHandler, port=8080):
    server_address = ('', port)
    httpd = server_class(server_address, handler_class)
    print(f"Mikroserwis dziala na porcie {port}...")
    httpd.serve_forever()

if __name__ == '__main__':
    run()
