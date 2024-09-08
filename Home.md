

# YouTube Analyzer

A biblioteca `YouTube Analyzer` facilita a extração e análise de metadados de vídeos públicos no YouTube. Além disso, permite o download de vídeos e legendas, análise de playlists, e filtragem de URIs de vídeo e áudio.

>[!Warning]  
> **Atenção:** Utilize esta biblioteca de forma responsável. Não compartilhe vídeos ou áudios baixados sem a devida autorização do proprietário. O foco da `youtube-analyzer` não é o download de vídeos/áudios, e erros podem ocorrer durante esses processos. A biblioteca se concentra na extração de informações de vídeos.

## Funcionalidades Principais

- [Obtenção de Metadados de Vídeos](#obter-detalhes-de-um-vídeo)
- [Análise de Playlists](#analisar-playlists)
- [Obter URIs de Vídeo](#obter-detalhes-de-uris-de-vídeos)
- [Obter URIs de Áudio](#obter-detalhes-de-uris-de-áudio)
- [Obter a melhor reolução disponível do vídeo](#obter-a-melhor-reolução-disponível-do-vídeo)
- [Obter a melhor faixa de àudio disponível no vídeo](#obter-a-melhor-faixa-de-àudio-disponível-no-vídeo)
- [Obter a stream que contém áudio embutido no vídeo](#obter-a-stream-que-contém-áudio-embutido-no-vídeo)
- [Download de Vídeos](#download-de-vídeos)
- [Download de Faixa de Áudio](#download-de-faixa-de-áudio)
- [Download de Vídeo na Melhor Resolução](#download-de-vídeo-com-a-melhor-resolução)


## Exemplos de Uso

### Obter Detalhes de um Vídeo

```python
from youtube_analyzer import VideoMetadates

yt = VideoMetadates()
url_video = 'URL_DO_VÍDEO'
video = yt.get_video_info(url_video=url_video)

print("Título:", video.title)
print("Descrição:", video.description)
print("Autor:", video.author)
print("Número de visualizações:", video.viewCount)
```

### Obter Legendas

```python
import os
from youtube_analyzer import Captions

url_video = 'URL_DO_VÍDEO'
lg = Captions(url_video=url_video)

# Diretório de saída
out = 'captions_dir'
os.makedirs(out, exist_ok=True)

captions = lg.captions_in_video
print("Legendas disponíveis:", captions.get_languages())

# Baixar legenda em português
captions.download_subtitles(language_code='pt', logs=True, out_dir=out)
```

### Analisar Playlists

>[!Note]  
> Playlists privadas não são suportadas.

```python
from youtube_analyzer import PlaylistMetadates

url_playlist = 'URL_DA_PLAYLIST'
pl = PlaylistMetadates()
playlist = pl.get_playlist_info(playlist_url=url_playlist)

print("Título:", playlist.playlist_name)
print("Descrição:", playlist.description)

# Exibir todos os vídeos
if not playlist.is_private:
    videos = playlist.get_all_videos
    for video in videos:
        print("Título:", video.get('title'))
        print("URL:", video.get('url_watch'))
```

### Obter Detalhes de URIs de Vídeo

```python
from youtube_analyzer import VideoMetadates

url_video = 'URL_DO_VÍDEO'
yt = VideoMetadates()
v = yt.get_video_info(url_video=url_video)

uris = v.uris_stream.get_resolutions
print("Resoluções disponíveis:", uris)

uri_filter = v.uris_stream.filter_resolution(resolution_filter='1280x720', typeuri='video/mp4')
print("URL de download:", uri_filter.url)
```

### Obter Detalhes de URIs de Áudio

```python
from youtube_analyzer import VideoMetadates

url_video = 'URL_DO_VÍDEO'
yt = VideoMetadates()
v = yt.get_video_info(url_video=url_video)

audio_uris = v.uris_stream.get_all_audios_quality
print("Qualidades de áudio disponíveis:", audio_uris)

audio_filter = v.uris_stream.filter_audio_quality(audio_quality='AUDIO_QUALITY_MEDIUM', type_audio='audio/mp4')
print("URL de download:", audio_filter.url)
```

### Obter a melhor reolução disponível do vídeo
>[!NOTE]
> O vídeo não contém áudio

```python
from youtube_analyzer import VideoMetadates

video = VideoMetadates()
info = video.get_video_info(url_video='url-aqui')

# obtendo objeto VideoStream
max_reso_video_stream = info.uris_stream.get_highest_resolution

print("Data de modificação:",max_reso_video_stream.lastModified)
print("fps:",max_reso_video_stream.fps)
print("tamanho bruto:",max_reso_video_stream.contentLength)

```

### Obter a melhor faixa de àudio disponível no vídeo

```python
from youtube_analyzer import VideoMetadates

video = VideoMetadates()
info = video.get_video_info(url_video='url-aqui')

# obtendo objeto AudioStream
audio_stream = info.uris_stream.get_best_audio_quality

print("Data de modificação:",audio_stream.lastModified)
print("Duração aproximada:",audio_stream.approxDurationMs)
print("tamanho :",audio_stream.contentLength)
print("Canais de áudio:",audio_stream.audioChannels)

```
### Obter a stream que contém áudio embutido no vídeo
>[!NOTE]
> Baixa resolução

```python
from youtube_analyzer import VideoMetadates

video = VideoMetadates()
info = video.get_video_info(url_video='url-video')

# obtendo objeto VideoStream

video_stream = info.uris_stream.get_format_contained_audio
print("Audio:",video_stream.audioQuality)
```
    
### Download de Vídeos

```python
import os
from youtube_analyzer import VideoMetadates

url_video = 'URL_DO_VÍDEO'
yt = VideoMetadates()
v = yt.get_video_info(url_video=url_video)

uri_filter = v.uris_stream.filter_resolution(resolution_filter='1280x720', typeuri='video/mp4')

if uri_filter:
    out = 'Videos'
    os.makedirs(out, exist_ok=True)
    uri_filter.download_video(title=v.title, output_dir=out, overwrite_output=True, logs=True)
else:
    print("Nenhuma resolução correspondente encontrada.")
```

### Download de Faixa de Áudio

```python
import os
from youtube_analyzer import VideoMetadates

url_video = 'URL_DO_VÍDEO'
yt = VideoMetadates()
v = yt.get_video_info(url_video=url_video)

audio_filter = v.uris_stream.filter_audio_quality(audio_quality='AUDIO_QUALITY_LOW', type_audio='audio/mp4')

if audio_filter:
    out = 'Audio'
    os.makedirs(out, exist_ok=True)
    audio_filter.download_audio(title=v.title, output_dir=out, overwrite_output=True, logs=True)
else:
    print("Nenhuma qualidade de áudio correspondente encontrada.")
```

### Download de Vídeo com a Melhor Resolução

>[!TIP]  
> Utilize a biblioteca [ffmpeg-for-python](https://pypi.org/project/ffmpeg-for-python/) para remuxar áudio e vídeo separados.

```python
import os
from youtube_analyzer import VideoMetadates
from ffmpeg_for_python import FFmpeg

url_video = 'URL_DO_VÍDEO'
yt = VideoMetadates()
v = yt.get_video_info(url_video=url_video)

# Obtém vídeo e áudio de melhor qualidade
uri_filter = v.uris_stream.filter_resolution(resolution_filter=v.uris_stream.get_highest_resolution.get('resolution'), typeuri=v.uris_stream.get_highest_resolution.get('typeUri'))
audio_filter = v.uris_stream.filter_audio_quality(type_audio=v.uris_stream.get_best_audio_quality.get('typeAudio'), audio_quality=v.uris_stream.get_best_audio_quality.get('audioQuality'))

out = 'Videos'
os.makedirs(out, exist_ok=True)

video_path = uri_filter.download_video(title=v.title, output_dir=out, overwrite_output=True, logs=True)
audio_path = audio_filter.download_audio(title=f'AUDIO_{v.title}', output_dir=out, overwrite_output=True, logs=True)

ffmpeg = FFmpeg()
ffmpeg.overwrite_output.input(video_path).input(audio_path).copy_codecs.run(capture_output=True)
```

>[!CAUTION]  
> Vídeos em resoluções superiores a 720p costumam ter áudio e vídeo separados. Use a lib mencionada para remuxar ambos.

--- 

## Contribuição

Se você deseja contribuir para o desenvolvimento da biblioteca, sinta-se à vontade para enviar pull requests ou abrir issues 

## Licença

A biblioteca `YouTube Analyzer` está licenciada sob a MIT License.

