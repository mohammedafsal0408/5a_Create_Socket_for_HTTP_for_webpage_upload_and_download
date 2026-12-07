# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program
## Server
```
import socket
import os

HOST = '127.0.0.1'
PORT = 8080

UPLOAD_FOLDER = 'uploads'
os.makedirs(UPLOAD_FOLDER, exist_ok=True)

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind((HOST, PORT))
server.listen(5)

print("HTTP File Server is running...")
print("Waiting for client connection...")

while True:
    conn, addr = server.accept()
    print("Client connected:", addr)

    try:
        request = b''

        while b'\r\n\r\n' not in request:
            chunk = conn.recv(4096)
            if not chunk:
                break
            request += chunk

        if not request:
            conn.close()
            continue

        header, body = request.split(b'\r\n\r\n', 1)
        lines = header.decode('utf-8').split('\r\n')
        method, path, version = lines[0].split()

        headers = {}
        for line in lines[1:]:
            if ':' in line:
                key, value = line.split(':', 1)
                headers[key.lower()] = value.strip()

        if method == 'POST' and path == '/upload':
            content_length = int(headers.get('content-length', 0))

            while len(body) < content_length:
                chunk = conn.recv(4096)
                if not chunk:
                    break
                body += chunk

            if len(body) != content_length:
                response = b'HTTP/1.1 400 Bad Request\r\nContent-Length: 0\r\nConnection: close\r\n\r\n'
            else:
                filename = os.path.basename(
                    headers.get('filename', 'uploaded.txt')
                )

                filepath = os.path.join(UPLOAD_FOLDER, filename)

                with open(filepath, 'wb') as file:
                    file.write(body)

                message = b'File uploaded successfully!'
                response = (
                    b'HTTP/1.1 200 OK\r\n'
                    b'Content-Length: ' + str(len(message)).encode() +
                    b'\r\nConnection: close\r\n\r\n' + message
                )

                print("File uploaded:", filename)

        elif method == 'GET':
            filename = os.path.basename(path.lstrip('/'))
            filepath = os.path.join(UPLOAD_FOLDER, filename)

            if os.path.isfile(filepath):
                with open(filepath, 'rb') as file:
                    file_data = file.read()

                response = (
                    b'HTTP/1.1 200 OK\r\n'
                    b'Content-Length: ' + str(len(file_data)).encode() +
                    b'\r\nConnection: close\r\n\r\n' + file_data
                )

                print("File downloaded:", filename)

            else:
                message = b'File not found!'
                response = (
                    b'HTTP/1.1 404 Not Found\r\n'
                    b'Content-Length: ' + str(len(message)).encode() +
                    b'\r\nConnection: close\r\n\r\n' + message
                )

        else:
            message = b'Invalid HTTP request'
            response = (
                b'HTTP/1.1 400 Bad Request\r\n'
                b'Content-Length: ' + str(len(message)).encode() +
                b'\r\nConnection: close\r\n\r\n' + message
            )

        conn.sendall(response)

    except Exception as e:
        print("Error:", e)

    finally:
        conn.close()
```
## Client
```
import socket

HOST = '127.0.0.1'
PORT = 8080

def send_request(request):
    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    client.connect((HOST, PORT))
    client.sendall(request)

    response = b''

    while True:
        data = client.recv(4096)
        if not data:
            break
        response += data

    client.close()
    return response

def upload_file(filename):
    with open(filename, 'rb') as file:
        file_data = file.read()

    request_header = (
        "POST /upload HTTP/1.1\r\n"
        f"Host: {HOST}\r\n"
        f"Filename: {filename}\r\n"
        f"Content-Length: {len(file_data)}\r\n"
        "Connection: close\r\n\r\n"
    ).encode()

    response = send_request(request_header + file_data)
    print("\nUpload response:")
    print(response.split(b'\r\n\r\n', 1)[1].decode())

def download_file(filename):
    request = (
        f"GET /{filename} HTTP/1.1\r\n"
        f"Host: {HOST}\r\n"
        "Connection: close\r\n\r\n"
    ).encode()

    response = send_request(request)

    header, body = response.split(b'\r\n\r\n', 1)

    if b'200 OK' in header:
        output_name = 'downloaded_' + filename

        with open(output_name, 'wb') as file:
            file.write(body)

        print("\nFile downloaded successfully:", output_name)
    else:
        print("\nDownload failed:")
        print(body.decode(errors='replace'))

if __name__ == "__main__":
    print("HTTP File Transfer Client")

    filename = input("Enter filename to upload: ")

    try:
        upload_file(filename)
        download_file(filename)

    except FileNotFoundError:
        print("File not found. Check the filename.")

    except Exception as e:
        print("Error:", e)
```
## OUTPUT

<img width="1547" height="1013" alt="image" src="https://github.com/user-attachments/assets/48edcf9e-b7f5-4a62-9e19-d79eace83d07" />

<img width="1552" height="1020" alt="image" src="https://github.com/user-attachments/assets/e97f360b-0940-4159-a846-2325cd45fbbb" />

## Result
Thus the socket for HTTP for web page upload and download created and Executed
