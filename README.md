# Workshop: Building MCP Applications with Spring AI

## 1 Setup installations (Before the workshop)
This section has detailed setup instructions for Ubuntu, Debian, Fedora, Windows and macOS. For the Linux flavors, it is recommended that this demo be implemented on bare-metal. With bare metal the local LLM is likely to use the available GPU. For Windows and macOS, an Ubuntu VM (`multipass`) should be used.

Resource requirements (from your laptop):
- A total RAM of 16GiB or more
- A total free disk space of 36 GiB
- 4 CPU cores
- An internet connection
- A GPU is good-to-have if you are running on bare-metal, but not a necessity

### 1.1 Ubuntu (bare-metal)
These instructions are for Ubuntu versions 22.04 and above.

#### 1.1.1 Install node and npm
The MCP Inspector needs nodejs 22 and above:
```
sudo snap install node --classic --channel=22/stable
```

#### 1.1.2 Install openjdk-21
```
sudo apt update && sudo apt install openjdk-21-jdk-headless -y
```

Next, jump to [snap installation](#16-install-the-needed-snaps) section.

### 1.2 Debian (bare-metal)
These instructions are for Debian versions 13 and above.
#### 1.2.1 Install snapd
Install snapd using instructions [here](https://snapcraft.io/docs/tutorials/install-the-daemon/debian/#tutorials-install-the-daemon-debian).
```
sudo apt update
sudo apt install snapd
export PATH=$PATH:/snap/bin
```
Log out and back in.

#### 1.2.2 Install node and npm
```
sudo snap install node --classic --channel=22/stable
```
#### 1.2.3 Install openjdk-21
```
sudo apt install -y openjdk-21-jdk-headless
```
Jump to [snap installation](#16-install-the-needed-snaps) section.

### 1.3 Fedora (bare-metal)
#### 1.3.1 Install snapd
```
sudo dnf install snapd
sudo ln -s /var/lib/snapd/snap /snap
export PATH=$PATH:/snap/bin
```
#### 1.3.2 Install node and npm
```
sudo snap install node --classic --channel=22/stable
```
#### 1.3.3 Install OpenJDK 21
```
sudo dnf install adoptium-temurin-java-repository
sudo fedora-third-party enable
sudo dnf install temurin-21-jdk
```
Jump to [snap installation](#16-install-the-needed-snaps) section.

### 1.4 Windows (Ubuntu VM)
#### 1.4.1 Install node and npm
Please ensure you install nodejs 22+.
```
winget install OpenJS.NodeJS.LTS
```
#### 1.4.2 Install multipass
Download [multipass-1.17.2+win-win64.msi](https://github.com/canonical/multipass/releases/download/v1.17.2/multipass-1.17.2+win-win64.msi) from the Multipass [releases page](https://github.com/canonical/multipass/releases/latest). Run the installer (administrator rights required). Open a new terminal afterwards, so that multipass is on your PATH.

Then launch a `multipass` Ubuntu 26.04 VM:
```
multipass launch 26.04 --cpus 4 --memory 12G --disk 36G --name mcp-demo
multipass shell mcp-demo
```
You are now logged into an Ubuntu 26.04 VM. **The rest of the instructions should be implemented within this VM.**

**Note**: As an alternative to multipass, you also create an Ubuntu 26.04 VM using VirtualBox. Follow [this video](https://www.youtube.com/watch?v=sBWTqVPB2MM).
#### 1.4.3 Install openjdk-21
Inside the Ubuntu VM, run these commands:
```
sudo apt update
sudo apt install -y openjdk-21-jdk-headless
```

Jump to [snap installation](#16-install-the-needed-snaps) section.

### 1.5 macOS (Ubuntu VM)
#### 1.5.1 Install node and npm
Please ensure you install nodejs 22+.
```
brew install node
```
#### 1.5.2 Install multipass

Download [multipass-1.17.2+mac-Darwin.pkg](https://github.com/canonical/multipass/releases/download/v1.17.2/multipass-1.17.2+mac-Darwin.pkg) from the Multipass [releases page](https://github.com/canonical/multipass/releases/latest) and run the installer package.

Then launch a `multipass` Ubuntu 26.04 VM:
```
multipass launch 26.04 --cpus 4 --memory 12G --disk 36G --name mcp-demo
multipass shell mcp-demo
```
You are now logged into an Ubuntu 26.04 VM. **The rest of the instructions should be implemented within this VM.**

**Note**: As an alternative to multipass, you also create an Ubuntu 26.04 VM using VirtualBox. Follow [this video](https://youtu.be/BFHMtfBWFAU?si=izQg-9X_uf-Z8Pd-).

#### 1.5.3 Install openjdk-21
Inside the Ubuntu VM, run these commands:
```
sudo apt update
sudo apt install -y openjdk-21-jdk-headless
```
Jump to [snap installation](#16-install-the-needed-snaps) section.

### 1.6 Install the needed snaps
This section is common to all the operating systems. If you are on Windows or macOS, please ensure you have shell'd into the Ubuntu VM we created.

#### 1.6.1 Install devpack-for-spring
```
sudo snap install devpack-for-spring --classic
```

#### 1.6.2 Install qwen3
Install the Qwen3 inference snap. The installation may take a few minutes.
```
sudo snap install qwen3
```
You may check qwen3's status with this command:
```
qwen3 status
```

The expected output is:
```
engine: cpu
services:
    server: active
    server-webui: active
entrypoints:
    openai:
        url: http://127.0.0.1:8338/v1
    webui:
        url: http://127.0.0.1:8339
model:
    name: qwen3-8b
```

Also, this curl command helps ensure that the model is loaded:
```
curl -s http://127.0.0.1:8338/v1/models
```
This should not report an `unavailable_error`. In practice it takes a minute or two to load the model. Retry the `curl` command until you
stop getting the `unavailable_error`. You cannot proceed if you see the `unavailable_error`.

## 2 Implementing an MCP server (20m)

### 2.1 Initialize the project
Initialize a Spring Boot project using `devpack-for-spring`:
```
devpack-for-spring boot start \
      --path $PWD/currency-converter-mcp \
      --project gradle-project \
      --language java \
      --boot-version 4.1.1 \
      --version 0.0.1-SNAPSHOT \
      --group com.example \
      --artifact demo \
      --name currency-converter-mcp \
      --description "A sample MCP server for currency conversions" \
      --package-name com.example.demo \
      --dependencies spring-ai-mcp-server,web \
      --packaging jar \
      --java-version 21
```
Note the dependencies used in the above command.


### 2.2 Implementation

#### 2.2.1 Implementing a CurrencyConverter using the frankfurter API 

Add the following code to `src/main/java/com/example/demo/CurrencyConverter.java`:
```
package com.example.demo;

import org.springframework.ai.mcp.annotation.McpTool;
import org.springframework.ai.mcp.annotation.McpToolParam;
import org.springframework.stereotype.Component;
import tools.jackson.databind.JsonNode;
import tools.jackson.databind.ObjectMapper;

import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

@Component
public class CurrencyConverter {

        private final HttpClient http = HttpClient.newHttpClient();
        private final ObjectMapper mapper = new ObjectMapper();

        @McpTool(description = "Convert an amount from one currency to another using today's exchange rate")
        public String convert(
                        @McpToolParam(description = "Source currency code, e.g. USD") String fromCurrency,
                        @McpToolParam(description = "Target currency code, e.g. EUR") String toCurrency,
                        @McpToolParam(description = "Amount to convert") double number) {
                if (number < 0) {
                        return "Error: amount must not be negative";
                }
                try {
                        var request = HttpRequest.newBuilder()
                                        .uri(URI.create("https://api.frankfurter.dev/v2/rate/" + fromCurrency + "/" + toCurrency))
                                        .GET().build();
                        var response = http.send(request, HttpResponse.BodyHandlers.ofString());
                        JsonNode json = mapper.readTree(response.body());
                        if (response.statusCode() != 200) {
                                return "Error: " + json.path("message").asString("HTTP " + response.statusCode());
                        }
                        double rate = json.get("rate").asDouble();
                        return "%s %s = %s %s (rate: %s)".formatted(number, fromCurrency, number * rate, toCurrency, rate);
                } catch (Exception e) {
                        return "Error: failed to fetch exchange rate: " + e.getMessage();
                }
        }

}
```

#### 2.2.2 Adding configuration properties

Add the following properties to `src/main/resources/application.properties`:
```
server.port=9090
spring.ai.mcp.server.protocol=STREAMABLE
```

### 2.3 Testing the MCP

#### 2.3.1 Run the application
Run the application using gradle:
```
./gradlew bootRun
```
#### 2.3.2 Find the IP address of the target instance
 - If you are running the demo in a VM, open a new terminal window and issue the following command:
   ```
   multipass info mcp-demo | grep "IP"
   ```
 - If you are running on bare-metal, please use the loopback IPv4 address `127.0.0.1`

#### 2.3.3 Test using MCP Inspector
In a new terminal on your **host**, issue the following command:
```
npx @modelcontextprotocol/inspector
```

This should open up a browser tab with the MCP Inspector UI. Follow these steps to run a test:
 - Click **Add Servers** -> **Add manually**
 - In the Add server window:
     - set `Server ID` to `currency-conversion-mcp`
     - set `Transport` to `streamable-http` and
     - set `URL` to `http://[ip-address]:9090/mcp` (use IP address from the previous step)
- Click **Add**. The Servers tab will show a new UI element for this MCP server.
  <img width="594" height="332" alt="Screenshot From 2026-11-28 12-20-18" src="https://github.com/user-attachments/assets/fe5f6328-57fb-4b88-9127-fd295338cc64" />

- Click the toggle button at the top-right of this UI element, to connect to the MCP server. A successful connection (or a failure) should be indicated by the user-interface.
  <img width="682" height="331" alt="Screenshot From 2026-11-28 12-21-05" src="https://github.com/user-attachments/assets/70dbef52-bf38-4614-a5a7-f397432c57ae" />

- If the connection is successful, click on the Tools tab. In the tools view, you should see the convert tool listed.
  <img width="700" height="359" alt="Screenshot From 2026-11-28 12-22-52" src="https://github.com/user-attachments/assets/b289dd4a-24fb-4f72-affe-20d76d0c84ff" />

- Click on convert. This should open up a dialog listing the tool-parameters.
  <img width="1008" height="554" alt="Screenshot From 2026-11-28 12-23-48" src="https://github.com/user-attachments/assets/16fcf26b-0db6-45c0-9cbd-3941f9aea611" />

- Entering valid values and clicking Execute Tool should show this:
  <img width="1005" height="194" alt="Screenshot From 2026-11-28 12-24-28" src="https://github.com/user-attachments/assets/1be178a5-3501-4794-bf57-45c18bcf06f5" />


The MCP server is now ready and we can move to the client implementation.

## 3 Extending a Spring AI-based chat-client with MCP (30m)
Do this in a new terminal window. Please ensure the MCP server application is running in its own terminal window.

### 3.1 Testing an existing chat-client application without MCP

#### 3.1.1 Shell into the VM (Windows/macOS only)
If you are working inside an Ubuntu VM, please access a new shell from the new terminal window:
```
multipass shell mcp-demo
```

#### 3.1.2 Clone an existing Spring AI chat-client application
```
git clone https://github.com/pushkarnk/spring-ai-chatclient.git && cd spring-ai-chatclient
```

#### 3.1.3 Update the LLM configuration
Run `qwen3 status` and note the `entrypoints.openai.url` and `model.name`:
```
$ qwen3 status
engine: cpu
services:
    server: active
    server-webui: active
entrypoints:
    openai:
        url: http://127.0.0.1:8338/v1
    webui:
        url: http://127.0.0.1:8339
model:
    name: qwen3-8b
```

Open `src/main/resources/application.properties` and update the following properties:
1. Change `spring.ai.openai.base-url` to the `entrypoints.openai.url` value above (please omit the `/v1`):
   ```
   spring.ai.openai.base-url=http://127.0.0.1:8338
   ```
2. Change `spring.ai.openai.chat.options.model` to the `model.name` value above:
   ```
   spring.ai.openai.chat.options.model=qwen3-8b
   ```
#### 3.1.4 Run the chat-client without MCP
Build the chat-client application:
```
./gradlew build -x test
```

Next, run the application:
```
java -jar ./build/libs/demo-0.0.1-SNAPSHOT.jar
```

Now, on the host, access the application in the browser using `http://[ip-address]:8080`. In the question-box, enter a question  like:
```
How many INR are 100 USD?
```
If you are running the Spring AI application and LLM in a VM, this could take a few minutes to return a response. The response is going to be factually wrong because qwen3
does not know the latest conversion rate. And that is why we want to augment the chat-client with an tool-callback to our MCP server.

### 3.2 Extending the chat-client to include MCP
Let us now configure the MCP server in the chat-client application and also modify the latter to make tool-callbacks.

#### 3.2.1 Configure the MCP server
Append the following line to `src/main/resources/application.properties`:
```
spring.ai.mcp.client.streamable-http.connections.currency.url=http://localhost:9090
```

#### 3.2.2 Add MCP client dependency
Add the following dependency to the `dependencies` block in `build.gradle`:
```
implementation 'org.springframework.ai:spring-ai-starter-mcp-client'
```

#### 3.2.3 Provide a ToolCallbackProvider to the ChatClient
Update `src/main/java/demo/chatclient/DemoChatService.java` to the following code:
```
package demo.chatclient;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.tool.ToolCallbackProvider;
import org.springframework.stereotype.Service;

@Service
public class DemoChatService implements DemoChatClient {

    private final ChatClient chatClient;

    public DemoChatService(ChatClient.Builder chatClientBuilder,
                    ToolCallbackProvider mcpToolCallbackProvider) {
        this.chatClient = chatClientBuilder
                .defaultToolCallbacks(mcpToolCallbackProvider)
                .build();
    }

    @SuppressWarnings("null")
    @Override
    public Answer askQuestion(Question question) {
        var response = chatClient.prompt()
            .user(question.question())
            .call()
            .content();
        return new Answer(response);
    }
}
```

### 3.3 Testing the chat-client with MCP
Once again, build the chat-client application:
```
./gradlew build -x test
```

And run the application:
```
java -jar ./build/libs/demo-0.0.1-SNAPSHOT.jar
```

Access the application in the browser using `http://[ip-address]:8080`. And ask the same question:
```
How many INR are 100 USD?
```

This can again take a few minutes if you are running this demo in a VM. But, the response this time is to-the-point
and using a very recent conversion rate. That's because the LLM invoked our currency conversion MCP server.

## 4 Further reading
- [What is MCP?](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)
- [Tutorial: Implementing an MCP server using Spring AI](https://ubuntu.com/developers/docs/tutorials/java-advanced/spring-ai/springai-mcp-server/)
- [Tutorial: Using an MCP server with an LLM chat-client](https://ubuntu.com/developers/docs/tutorials/java-advanced/spring-ai/springai-mcp-use/#springai-mcp-use)
- [Model Context Protocol - Spring AI Reference](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-overview.html)
