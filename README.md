from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import openai
import os

# OpenAI API 키 환경 변수에서 불러오기
openai.api_key = os.getenv("OPENAI_API_KEY")

app = FastAPI(title="AI Text Generator API")

class Prompt(BaseModel):
    prompt: str

@app.post("/chat")
async def chat(prompt: Prompt):
    try:
        response = openai.ChatCompletion.create(
            model="gpt-3.5-turbo",
            messages=[{"role": "user", "content": prompt.prompt}]
        )
        reply = response["choices"][0]["message"]["content"]
        return {"response": reply}
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))fastapi
uvicorn
openai
pydantic# AI Text Generator API (FastAPI + OpenAI)

이 프로젝트는 OpenAI API를 사용해 텍스트 응답을 생성하는 간단한 API입니다.
