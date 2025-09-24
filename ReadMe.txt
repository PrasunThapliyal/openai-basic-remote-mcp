24 Sept 2025
============

---------------------------------
ref: Setting up development environment (Javascript)
	https://platform.openai.com/docs/libraries?language=javascript

Create and export an API key
	https://platform.openai.com/api-keys
		Sign in with Google
		No Credit Card Asked

	Bash
		export OPENAI_API_KEY="your_api_key_here"
		
		OpenAI SDKs are configured to automatically read your API key from the system environment

Install an official SDK (Javascript)
	To use the OpenAI API in server-side JavaScript environments like Node.js, Deno, or Bun, you can use the 
	official OpenAI SDK for TypeScript and JavaScript. 
	Get started by installing the SDK using npm or your preferred package manager
	
	npm install openai

Extend the model with tools - Remote MCP
  import OpenAI from "openai";
  const client = new OpenAI();

  const resp = await client.responses.create({
    model: "gpt-5",
    tools: [
      {
        type: "mcp",
        server_label: "dmcp",
        server_description: "A Dungeons and Dragons MCP server to assist with dice rolling.",
        server_url: "https://dmcp-server.deno.dev/sse",
        require_approval: "never",
      },
    ],
    input: "Roll 2d4+1",
  });

  console.log(resp.output_text);

Execute the code with 
	Bash
		node example.mjs (or the equivalent command for Deno or Bun). 
	
	In a few moments, you should see the output of your API request.
---------------------------------
---------------------------------
---------------------------------
Interaction at the terminal
--
root@Prasun2024Dell:~/dev/AI/OpenAI/basic_function_calling# npm install openai

added 1 package in 1s

root@Prasun2024Dell:~/dev/AI/OpenAI/basic-remote-mcp# node example.mjs 
You rolled 9.
root@Prasun2024Dell:~/dev/AI/OpenAI/basic-remote-mcp# 
---------------------------------
---------------------------------
---------------------------------
---------------------------------
Github

echo "# openai-basic-remote-mcp" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/PrasunThapliyal/openai-basic-remote-mcp.git
git push -u origin main
---------------------------------
